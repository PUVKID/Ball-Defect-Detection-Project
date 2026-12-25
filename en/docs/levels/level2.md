<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Ball-Defect-Detection-Project&view=level&level=2)

**Reading levels** · [1 Beginner](level1.md) · **2 Explorer** · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Ball Defect Detection · Level 2 — Explorer

## Keep the inputs, detector and rule separate

The notebook groups similar images, trains under different preprocessing conditions and evaluates held-out folds. The detector outputs ball locations. The layout or count rule consumes those detections to answer a separate decision question.

Compare raw, single-filter and combined-filter cases only under the conditions identified in their records. Presentation revisions help explain those comparisons. They do not supply separate training results.

The filter changes the image presented to YOLOv8n.

A brighter edge can help localize the ball or turn background noise into a false positive.

[Full project guide](../../README.md) · [Korean level 2](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)

## Materials at this reading level

- [Manuscript 1 · Initial filter comparison](../revisions/paper-1.md#user-content-reading-level-2)
- [Manuscript 2 · Wording and presentation](../revisions/paper-2.md#user-content-reading-level-2)
- [Manuscript 3 · YOLOv8n experiment details](../revisions/paper-3.md#user-content-reading-level-2)
- [Manuscript 4 · Checking tables and supporting records](../revisions/paper-4.md#user-content-reading-level-2)
- [Manuscript 5 · Reconstructing figures from saved results](../revisions/paper-5.md#user-content-reading-level-2)
- [Final manuscript · Full version and earlier variants](../revisions/paper-final.md#user-content-reading-level-2)
- [Presentation 1 · Twelve main slides and an appendix](../revisions/talk-1.md#user-content-reading-level-2)
- [Presentation 2 · Twenty-slide comparison](../revisions/talk-2.md#user-content-reading-level-2)
- [Presentation 3 · Visual assets and consistency](../revisions/talk-3.md#user-content-reading-level-2)
- [Earlier final presentation · Twenty-slide PDF/PPTX](../revisions/talk-final.md#user-content-reading-level-2)
- [Presentation 4 · Script and transitions](../revisions/talk-4.md#user-content-reading-level-2)
- [Presentation 5 · Readability and rehearsal materials](../revisions/talk-5.md#user-content-reading-level-2)
- [Presentation 6 · Research diagrams and filter colors](../revisions/talk-6.md#user-content-reading-level-2)
- [Presentation 7 · Closing-slide cleanup](../revisions/talk-7.md#user-content-reading-level-2)
- [Final notebook · Detection and count-rule diagnostics](../revisions/code-final.md#user-content-reading-level-2)
- [Earlier Docker runs · Preserved experiment results](../revisions/legacy.md#user-content-reading-level-2)
