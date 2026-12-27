<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Ball-Defect-Detection-Project&view=level&level=1)

**Reading levels** · **1 Beginner** · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Ball Defect Detection · Level 1 — Beginner

## Follow a ball from image to decision

YOLOv8n locates small balls in an image. The workflow compares preprocessing filters, then the final notebook also evaluates a separate layout or count rule. Finding a ball and deciding whether a layout meets the rule are different steps. For the normal-image condition with seed 42, 474 of 500 unfiltered images (94.8%) and 490 of 500 Invert+CLAHE images (98.0%) passed Strict Acc. An image passes when all labeled ball centers are matched and there are no extra detections.

| If you are reading… | Start with… |
| --- | --- |
| The detection task | The original image and which detections were missed or added. |
| The study's result | The matching manuscript stage and saved condition. |
| The slide deck | The presentation revision that shows the result and its labels. |

Can the detector still find a ball when it covers only a few pixels?

Start with a missed detection and inspect the original frame.

[Full project guide](../../README.md) · [Korean level 1](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)

## Materials at this reading level

- [Manuscript 1 · Initial filter comparison](../revisions/paper-1.md#user-content-reading-level-1)
- [Manuscript 2 · Wording and presentation](../revisions/paper-2.md#user-content-reading-level-1)
- [Manuscript 3 · YOLOv8n experiment details](../revisions/paper-3.md#user-content-reading-level-1)
- [Manuscript 4 · Checking tables and supporting records](../revisions/paper-4.md#user-content-reading-level-1)
- [Manuscript 5 · Reconstructing figures from saved results](../revisions/paper-5.md#user-content-reading-level-1)
- [Final manuscript · Full version and earlier variants](../revisions/paper-final.md#user-content-reading-level-1)
- [Presentation 1 · Twelve main slides and an appendix](../revisions/talk-1.md#user-content-reading-level-1)
- [Presentation 2 · Twenty-slide comparison](../revisions/talk-2.md#user-content-reading-level-1)
- [Presentation 3 · Visual assets and consistency](../revisions/talk-3.md#user-content-reading-level-1)
- [Earlier final presentation · Twenty-slide PDF/PPTX](../revisions/talk-final.md#user-content-reading-level-1)
- [Presentation 4 · Script and transitions](../revisions/talk-4.md#user-content-reading-level-1)
- [Presentation 5 · Readability and rehearsal materials](../revisions/talk-5.md#user-content-reading-level-1)
- [Presentation 6 · Research diagrams and filter colors](../revisions/talk-6.md#user-content-reading-level-1)
- [Presentation 7 · Closing-slide cleanup](../revisions/talk-7.md#user-content-reading-level-1)
- [Final notebook · Detection and count-rule diagnostics](../revisions/code-final.md#user-content-reading-level-1)
- [Earlier Docker runs · Preserved experiment results](../revisions/legacy.md#user-content-reading-level-1)
