# Final notebook · Detection and count-rule diagnostics

[Project overview](../../README.md#all-revisions) · [한국어](../../../docs/revisions/code-final.md) · [Manuscript status](../../../docs/%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md)

[1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5)

<div id="reading-level-1"></div>

## LEVEL 1 · Beginner

The notebook evaluates detected ball locations and computes a separate rule-based layout or count check.

[Same level in Korean](../../../docs/revisions/code-final.md#user-content-reading-level-1)

<div id="reading-level-2"></div>

## LEVEL 2 · Explorer

The workflow groups similar images, trains under different preprocessing conditions and evaluates the held-out folds. The public configuration notes list 30 training epochs, five outer folds and a 10% inner validation split for filter training.

[Same level in Korean](../../../docs/revisions/code-final.md#user-content-reading-level-2)

<div id="reading-level-3"></div>

## LEVEL 3 · Practitioner

Read the notebook configuration and input-label checks first. Reproduction requires the matching source images and weights.

[Same level in Korean](../../../docs/revisions/code-final.md#user-content-reading-level-3)

<div id="reading-level-4"></div>

## LEVEL 4 · Advanced

Strict Acc counts images where all labeled centers are matched without extra detections. The notebook calculates held-out mAP50 and mAP50–95 separately.

[Same level in Korean](../../../docs/revisions/code-final.md#user-content-reading-level-4)

<div id="reading-level-5"></div>

## LEVEL 5 · Expert

Keep the manuscript-reported conditions and the notebook’s additional diagnostic cases distinct. Detection metrics and downstream layout decisions use different criteria.

[Same level in Korean](../../../docs/revisions/code-final.md#user-content-reading-level-5)
