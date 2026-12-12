<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="ball-yolov8n-filter-paper.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Ball-Defect-Detection-Project&amp;view=doc&amp;file=docs%2Flatest%2Fball-yolov8n-filter-paper.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-yolov8n-기반-볼-검출을-위한-단일-및-복합-전처리-필터의-성능-비교"></a>

# YOLOv8n 기반 볼 검출을 위한 단일 및 복합 전처리 필터의 성능 비교

<!-- reading-levels17:start -->
<details>
<summary><strong>읽기 수준 선택</strong></summary>

| 레벨 | 읽는 목적 |
| :---: | :--- |
| **[LEVEL 1 - Beginner](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)** | 목적과 입력·출력을 쉬운 말로 이해하기 |
| **[LEVEL 2 - Explorer](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)** | 주요 기능과 전체 처리 흐름 살펴보기 |
| **[LEVEL 3 - Practitioner](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)** | 설정·실행 순서와 결과 확인하기 |
| **[LEVEL 4 - Advanced](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)** | 구현 선택과 조건·한계 비교하기 |
| **[LEVEL 5 - Expert](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)** | 세부 근거와 재현 조건 검토하기 |

</details>
<!-- reading-levels17:end -->

<a id="paper-errata-20261120"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 기존 원고와 정정 안내

기존 5 쪽 HWP·PDF는 원문 그대로 보존합니다. 원고 그림의 세 값에 남은 이중 반올림 표시와 반복 문단을 별도 [논문 정정 안내](../../발표자료/5차/논문_정정안내.pdf)에서 구분해 설명합니다.

발표 그래프는 저장된 원정밀도 값에서 한 번 반올림한 표시를 사용합니다.

원고를 인용할 때 이 안내를 함께 확인합니다.


같은 연구의 3쪽 축약본·5쪽 전체본·별도 요약을 정리한 최종 단계입니다.  
현재 5쪽 전체 원고와 같은 판의 HWP는 로컬에 보존하며 공개 안내에서는 작성·게재 상태를 확인합니다.

[목적·구성·사용법·결과의 상세 안내](../revisions/paper-final.md) · [프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md)

<a id="-이-자료를-읽는-순서"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 이 자료를 읽는 순서

1.

초록과 방법에서 단일·복합 필터의 연구 질문을 확인합니다.
2. 자료 분할과 조건별 재학습 여부를 읽고 평가 단위를 구분합니다.
3. 단일·복합·잡음·반복 결과를 표별로 비교하고 기준 Original과의 차이를 봅니다.
4. Strict Acc의 정의와 내부 train/val 중복 한계를 확인한 뒤 결과를 인용합니다.

<a id="-연결된-내용"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 연결된 내용

| 구성 | 읽을 내용 |
| :---: | :--- |
| **전체 원고 선택** | 5 쪽은 연구의 방법·조건·표·해석을 담은 전체 본문이며 3쪽 축약본으로 대체하지 않습니다. |
| **원고 계보** | 최종 5 쪽 HWP는 3차 HWP와 같습니다.<br>작성·축약 형식의 차이를 새 연구로 세지 않습니다. |
| **필터 비교** | 단일 10 종과 순차 복합 5 종을 Original 기준과 비교합니다. |
| **조건별 재학습** | 미지 촬영 조건에 고정 모델을 바로 적용한 평가와 구분합니다. |
| **두 지표** | 경계 상자 mAP50-95와 모든 볼을 맞추고 추가 검출이 없는 Strict Acc를 구분합니다. |
| **반복과 잡음** | 일반 조건과 잡음 표준편차 40·80, 세 시드 반복을 나누어 읽습니다. |

<a id="-해석-범위"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 해석 범위

일반 영상 단일 시드에서 Gamma0.3의 mAP50-95는 96.70%, Original은 96.53%로 원고가 보고합니다.

차이는 0.17%p이며 작은 차이를 무조건적인 우위로 확대하지 않습니다.

<details>
<summary><strong>파일·크기·SHA-256과 자료 연결</strong></summary>

이 표의 바이트 수와 SHA-256은 원고의 당시 기록값입니다.  
링크는 현재 작성·게재 상태 안내로 연결되며, 연결된 안내 파일의 크기·해시를 뜻하지 않습니다.  
미게재 원고 본문과 편집 원본은 로컬에 보존하며 공개하지 않습니다.

| 원문 파일 | 바이트 | SHA-256 |
| :---: | ---: | :--- |
| <a id="layout18-table-2-row-1"></a> [작성·게재 상태](../%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md) | 420646 | `1a5074e28a0003d873e11d2d71eedc86a4a26bd098ed2360fd5418e4b32cd226` |
| <a id="layout18-table-2-row-2"></a> [작성·게재 상태](../%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md) | 528384 | `9328b43ab033f7fef1bc8d43fb6ba8a58b525b4b0663301e659d53697c700a27` |


</details>

[전체 설명으로 이동](../revisions/paper-final.md)
