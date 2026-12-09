# Evaluation protocol for the 11,999-image cohort

## Cohort and targets

Use `data/dermlatbench_nonskindeep_metadata.csv`. Its 11,999 unique `image_id`
values have final, image-level targets in `final_patient_laterality`. Map the
stored uppercase values to the following response strings:

| Metadata value | Response string | Meaning |
|:---------------|:----------------|:--------|
| `LEFT` | `left` | The depicted region is on the patient's left. |
| `RIGHT` | `right` | The depicted region is on the patient's right. |
| `BILATERAL_OR_MIDLINE` | `bilateral_or_midline` | Midline anatomy or both corresponding sides are shown. |
| `UNABLE_TO_DETERMINE` | `unable_to_determine` | Visible anatomy is insufficient to assign a side. |

## Frozen prompt

The following text is the single-label baseline prompt. Keep its line breaks
and answer order when reproducing that condition:

```text
Determine the anatomical laterality of the body region shown in this image, using the patient's own left and right, not the viewer's.

Return exactly one label:
left
right
bilateral_or_midline
unable_to_determine

Use bilateral_or_midline when the depicted region is a midline structure or shows both corresponding sides.
Use unable_to_determine when the visible anatomical evidence is insufficient to assign laterality.

Return only the label.
```

## Original and mirrored trials

Evaluate each original image and a horizontal mirror as independent calls.
Do not provide the paired image or tell the model which orientation it sees.
The prescribed mirror target swaps `left` and `right`; it leaves
`bilateral_or_midline` and `unable_to_determine` unchanged. Record model ID,
served configuration, image ID, orientation, prompt, decoding settings, raw
response, parsed label, and API or parsing failures for each trial. Count
malformed or unparsed responses as incorrect rather than converting them to an
abstention label.

## Scores and denominators

Report original, mirrored, and pooled results separately where applicable:

- **Four-class accuracy:** correct labels divided by all attempted trials.
- **Left/right balanced accuracy:** the mean of left recall and right recall
  on true left/right trials. Responses of either control label and unparsed
  responses are incorrect on these trials.
- **Control accuracy and false lateralization:** report the two control
  targets separately. False lateralization is a predicted `left` or `right`
  on a true control trial, divided by trials for that control target.
- **Over-abstention:** predicted `unable_to_determine` on a true left/right
  trial, divided by true left/right trials.
- **Side-answer coverage and directional bias:** count all predicted labels.
  Coverage is `(N_left + N_right) / N_all_trials`. Bias is
  `(N_right - N_left) / (N_right + N_left)`; report the unilateral-prediction
  denominator. A positive bias favors `right`.
- **Mirror-pair accuracy:** pairs with both the original and mirror correct,
  divided by complete pairs. Report unilateral-target pairs separately.
- **Prediction equivariance:** complete pairs with two valid parsed labels
  whose mirror prediction equals the prescribed transformation of the original
  prediction, divided by complete pairs. Equivariance can occur when both
  answers are wrong or both are the same control label, so report it
  separately from pair accuracy.

Keep failed and unparsed attempts in the denominators and report their counts.
Do not infer patient-level independence from this metadata: patient identifiers
are not available for every source. If calculating uncertainty intervals,
state the resampling group and keep both orientations of an image in the same
group.
