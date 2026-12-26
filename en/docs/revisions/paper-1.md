# Manuscript 1 · Initial filter comparison

[Project overview](../../README.md#all-revisions) · [한국어](../../../docs/revisions/paper-1.md) · [Manuscript status](../../../docs/%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md)

[1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5)

<div id="reading-level-1"></div>

## LEVEL 1 · Beginner

The early manuscript asks how preprocessing affects tiny-ball detection in images.

[Same level in Korean](../../../docs/revisions/paper-1.md#user-content-reading-level-1) · [Next stage](paper-2.md#user-content-reading-level-1)

<div id="reading-level-2"></div>

## LEVEL 2 · Explorer

It compares the original image condition with single filters and sequential combinations.

[Same level in Korean](../../../docs/revisions/paper-1.md#user-content-reading-level-2) · [Next stage](paper-2.md#user-content-reading-level-2)

<div id="reading-level-3"></div>

## LEVEL 3 · Practitioner

Read the input, noise setting and seed beside each result. The comparison includes ten single filters and five combinations.

[Same level in Korean](../../../docs/revisions/paper-1.md#user-content-reading-level-3) · [Next stage](paper-2.md#user-content-reading-level-3)

<div id="reading-level-4"></div>

## LEVEL 4 · Advanced

The reported setup retrains under the corresponding filter condition. Similar-image groups are kept together across the outer evaluation split.

[Same level in Korean](../../../docs/revisions/paper-1.md#user-content-reading-level-4) · [Next stage](paper-2.md#user-content-reading-level-4)

<div id="reading-level-5"></div>

## LEVEL 5 · Expert

The manuscript compares Gamma 0.3 with unfiltered images in a single clean-image run.

| Preprocessing | mAP50–95 |
| --- | ---: |
| Gamma 0.3 | 96.70% |
| Original | 96.53% |

The 0.17-percentage-point difference describes this run. The guide evaluates filter performance separately for other noise and seed conditions.

[Same level in Korean](../../../docs/revisions/paper-1.md#user-content-reading-level-5) · [Next stage](paper-2.md#user-content-reading-level-5)
