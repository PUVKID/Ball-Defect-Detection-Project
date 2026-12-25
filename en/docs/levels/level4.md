<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Ball-Defect-Detection-Project&view=level&level=4)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · **4 Advanced** · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Ball Defect Detection · Level 4 — Advanced

## Distinguish detector and rule outputs

| Output | How it is counted |
| --- | --- |
| Strict Acc | All labeled centers in an image are matched, with no extra detections. |
| mAP50 and mAP50–95 | Held-out detector metrics, reported separately from the image-level matching rule. |
| Count or layout decision | The notebook's downstream rules use detected positions or counts to evaluate the arrangement. |

The final notebook includes additional diagnostic cases. Keep them distinct from manuscript-reported conditions when tracing the code or comparing scores.

Separate the effect of filtering from the effect of the detector.

Keep input resolution, split and box matching fixed.

[Full project guide](../../README.md) · [Korean level 4](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)

## Materials at this reading level

- [Manuscript 1 · Initial filter comparison](../revisions/paper-1.md#user-content-reading-level-4)
- [Manuscript 2 · Wording and presentation](../revisions/paper-2.md#user-content-reading-level-4)
- [Manuscript 3 · YOLOv8n experiment details](../revisions/paper-3.md#user-content-reading-level-4)
- [Manuscript 4 · Checking tables and supporting records](../revisions/paper-4.md#user-content-reading-level-4)
- [Manuscript 5 · Reconstructing figures from saved results](../revisions/paper-5.md#user-content-reading-level-4)
- [Final manuscript · Full version and earlier variants](../revisions/paper-final.md#user-content-reading-level-4)
- [Presentation 1 · Twelve main slides and an appendix](../revisions/talk-1.md#user-content-reading-level-4)
- [Presentation 2 · Twenty-slide comparison](../revisions/talk-2.md#user-content-reading-level-4)
- [Presentation 3 · Visual assets and consistency](../revisions/talk-3.md#user-content-reading-level-4)
- [Earlier final presentation · Twenty-slide PDF/PPTX](../revisions/talk-final.md#user-content-reading-level-4)
- [Presentation 4 · Script and transitions](../revisions/talk-4.md#user-content-reading-level-4)
- [Presentation 5 · Readability and rehearsal materials](../revisions/talk-5.md#user-content-reading-level-4)
- [Presentation 6 · Research diagrams and filter colors](../revisions/talk-6.md#user-content-reading-level-4)
- [Presentation 7 · Closing-slide cleanup](../revisions/talk-7.md#user-content-reading-level-4)
- [Final notebook · Detection and count-rule diagnostics](../revisions/code-final.md#user-content-reading-level-4)
- [Earlier Docker runs · Preserved experiment results](../revisions/legacy.md#user-content-reading-level-4)
