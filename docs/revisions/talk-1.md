<!-- portfolio-doc-nav:start -->

[프로젝트 개요](../../README.md) · [포트폴리오에서 보기 ↗](https://puvkid.github.io/PUVKID/?lang=ko#project=Ball-Defect-Detection-Project&view=doc&file=docs%2Frevisions%2Ftalk-1.md)

**읽기 수준** · [1 입문](#user-content-reading-level-1) · [2 초급](#user-content-reading-level-2) · [3 중급](#user-content-reading-level-3) · [4 고급](#user-content-reading-level-4) · [5 전문가](#user-content-reading-level-5)

[한국어](talk-1.md) · [English overview](../../en/README.md)

<!-- portfolio-doc-nav:end -->

<a id="-발표자료-1차--12장-본발표와-3장-부록"></a>

# 발표 자료 1차·12장 본 발표와 3장 부록

<!-- reading-levels17:start -->
읽기 수준 · [레벨 1 · 입문](#user-content-reading-level-1) · [레벨 2 · 초급](#user-content-reading-level-2) · [레벨 3 · 중급](#user-content-reading-level-3) · [레벨 4 · 고급](#user-content-reading-level-4) · [레벨 5 · 전문가](#user-content-reading-level-5)

<details open>
<summary><strong>레벨 1 · 입문 — 목적과 동작부터</strong></summary>

<div id="reading-level-1"></div>

<a id="level-1---beginner"></a>

## 레벨 1 · 입문

[English · same level](../../en/docs/revisions/talk-1.md#user-content-reading-level-1) · [다음 · 발표 자료 2차·비교 사진을 분리한 20장 발표](talk-2.md#user-content-reading-level-1)

<a id="semantic-local-talk-1-level-1"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 필터 비교 연구를 12장 본 발표 600초와 3장 부록으로 설명한 초기 발표 구성입니다. |
| **변경** | 논문의 표·그림을 발표 흐름으로 구성했습니다. 2차에서는 비교 사진과 설명을 나누어 20장으로 바뀝니다. |
| **조건** | 500장 사진과 볼 위치 표시를 준비하고 원본·필터 사진으로 모델을 학습합니다.<br>예측한 볼 상자를 정답과 비교한 뒤 영상의 배치 규칙을 확인합니다.<br>서로 비슷한 사진은 바깥 평가 묶음에서 함께 취급합니다. |
| **동작** | 1.<br>이 차수의 변경 설명을 읽고 [발표 7차 PDF](../../%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C/7%EC%B0%A8/%EC%B6%94%EA%B3%84%ED%95%99%EC%88%A0%EB%8C%80%ED%9A%8C_%EC%B5%9C%EC%A2%85%EB%B0%9C%ED%91%9C.pdf)에서 대응하는 발표 흐름을 봅니다. |
| **결과** | 600초는 슬라이드에 배정한 목표 시간입니다.<br>실제 발화 시간이나 발표 평가 점수를 뜻하지 않으므로 리허설에서 확인합니다. |

### LEVEL 1·12장 본 발표와 3장 부록

**12장 본 발표와 3장 부록**을 읽는 단계입니다.

총 15장 중 앞 12장의 목표 시간 합은 600초, 부록 3장의 배정 시간은 0초입니다.

실제 발화 시간이나 발표 점수를 측정한 값은 아닙니다.

먼저 자료의 역할을 확인한 뒤 아래의 확인 점을 따라가세요.

뒤 차수의 변경을 이 단계에서 이미 완료한 일로 바꾸지 않습니다.

| 조건·자료 | 의미와 확인 방법 |
| :---: | :--- |
| <a id="layout18-table-1-row-1"></a> 당시의 대상·조건 | 총 15장 중 앞 12장의 목표 시간 합은 600초, 부록 3장의 배정 시간은 0초입니다.<br>실제 발화 시간이나 발표 점수를 측정한 값은 아닙니다. |
| <a id="layout18-table-1-row-2"></a> 사용·확인·한계 | 검사기는 JSON과 PPTX 차트의 15 유효자리 및 1·2 자리 표시, 노트/대본 발화 대응을 봅니다.<br>현재 첨부 최종 발표와 당시 구성의 역할을 구분하고 입력 JSON/자산을 먼저 준비합니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)

</details>

<details>
<summary><strong>레벨 2 · 초급 — 구성과 연결 원리</strong></summary>

<div id="reading-level-2"></div>

<a id="level-2---explorer"></a>

## 레벨 2 · 초급

[English · same level](../../en/docs/revisions/talk-1.md#user-content-reading-level-2) · [다음 · 발표 자료 2차·비교 사진을 분리한 20장 발표](talk-2.md#user-content-reading-level-2)

<a id="semantic-local-talk-1-level-2"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 필터 비교 연구를 12장 본 발표 600초와 3장 부록으로 설명한 초기 발표 구성입니다. |
| **변경** | 논문의 표·그림을 발표 흐름으로 구성했습니다. 2차에서는 비교 사진과 설명을 나누어 20장으로 바뀝니다. |
| **조건** | 유사 영상 그룹 기반 외부 5 겹 분할 →조건별 학습 →검출 →중심 매칭 →영상 판정·mAP 집계 순서입니다.<br>단일 10 종·순차 복합 5 종 필터와 원본을 비교합니다.<br>잡음 실험은 일반 조건과 별도로 읽습니다. |
| **동작** | 1.<br>이 차수의 변경 설명을 읽고 [발표 7차 PDF](../../%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C/7%EC%B0%A8/%EC%B6%94%EA%B3%84%ED%95%99%EC%88%A0%EB%8C%80%ED%9A%8C_%EC%B5%9C%EC%A2%85%EB%B0%9C%ED%91%9C.pdf)에서 대응하는 발표 흐름을 봅니다. |
| **결과** | 600초는 슬라이드에 배정한 목표 시간입니다.<br>실제 발화 시간이나 발표 평가 점수를 뜻하지 않으므로 리허설에서 확인합니다. |

### LEVEL 2·12장 본 발표와 3장 부록

12장 본 발표와 3장 부록에서는 입력 자료와 결과물 사이의 연결을 봅니다.

검사기는 JSON과 PPTX 차트의 15 유효자리 및 1·2 자리 표시, 노트/대본 발화 대응을 봅니다.

현재 첨부 최종 발표와 당시 구성의 역할을 구분하고 입력 JSON/자산을 먼저 준비합니다.

각 산출물이 연구·계산·설명 중 어느 역할인지 나누면 차수의 의미가 분명해집니다.

| 조건·자료 | 의미와 확인 방법 |
| :---: | :--- |
| <a id="layout18-table-6-row-1"></a> 당시의 대상·조건 | 총 15장 중 앞 12장의 목표 시간 합은 600초, 부록 3장의 배정 시간은 0초입니다.<br>실제 발화 시간이나 발표 점수를 측정한 값은 아닙니다. |
| <a id="layout18-table-6-row-2"></a> 사용·확인·한계 | 검사기는 JSON과 PPTX 차트의 15 유효자리 및 1·2 자리 표시, 노트/대본 발화 대응을 봅니다.<br>현재 첨부 최종 발표와 당시 구성의 역할을 구분하고 입력 JSON/자산을 먼저 준비합니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)

</details>

<details>
<summary><strong>레벨 3 · 중급 — 준비·실행·결과 확인</strong></summary>

<div id="reading-level-3"></div>

<a id="level-3---practitioner"></a>

## 레벨 3 · 중급

[English · same level](../../en/docs/revisions/talk-1.md#user-content-reading-level-3) · [다음 · 발표 자료 2차·비교 사진을 분리한 20장 발표](talk-2.md#user-content-reading-level-3)

<a id="semantic-local-talk-1-level-3"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 필터 비교 연구를 12장 본 발표 600초와 3장 부록으로 설명한 초기 발표 구성입니다. |
| **변경** | 논문의 표·그림을 발표 흐름으로 구성했습니다. 2차에서는 비교 사진과 설명을 나누어 20장으로 바뀝니다. |
| **조건** | A +B는 A 뒤 B 적용 순서입니다.<br>일반 영상은 원본·단일·복합, 노이즈는 원본·단일 필터 범위입니다.<br>파라미터는 원문 설정이며 모든 역 순·가능 조합이나 최적 값 탐색을 뜻하지 않습니다. |
| **동작** | 1.<br>이 차수의 변경 설명을 읽고 [발표 7차 PDF](../../%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C/7%EC%B0%A8/%EC%B6%94%EA%B3%84%ED%95%99%EC%88%A0%EB%8C%80%ED%9A%8C_%EC%B5%9C%EC%A2%85%EB%B0%9C%ED%91%9C.pdf)에서 대응하는 발표 흐름을 봅니다. |
| **결과** | 600초는 슬라이드에 배정한 목표 시간입니다.<br>실제 발화 시간이나 발표 평가 점수를 뜻하지 않으므로 리허설에서 확인합니다. |

### LEVEL 3·12장 본 발표와 3장 부록

이 단계의 파일을 열고 입력 준비 →처리 →결과 확인 순서로 읽으세요.

총 15장 중 앞 12장의 목표 시간 합은 600초, 부록 3장의 배정 시간은 0초입니다.

실제 발화 시간이나 발표 점수를 측정한 값은 아닙니다.

검사기는 JSON과 PPTX 차트의 15 유효자리 및 1·2 자리 표시, 노트/대본 발화 대응을 봅니다.

현재 첨부 최종 발표와 당시 구성의 역할을 구분하고 입력 JSON/자산을 먼저 준비합니다.

필요한 입력이 없으면 실행/검토를 완료했다고 보고하지 않습니다.

| 조건·자료 | 의미와 확인 방법 |
| :---: | :--- |
| <a id="layout18-table-11-row-1"></a> 당시의 대상·조건 | 총 15장 중 앞 12장의 목표 시간 합은 600초, 부록 3장의 배정 시간은 0초입니다.<br>실제 발화 시간이나 발표 점수를 측정한 값은 아닙니다. |
| <a id="layout18-table-11-row-2"></a> 사용·확인·한계 | 검사기는 JSON과 PPTX 차트의 15 유효자리 및 1·2 자리 표시, 노트/대본 발화 대응을 봅니다.<br>현재 첨부 최종 발표와 당시 구성의 역할을 구분하고 입력 JSON/자산을 먼저 준비합니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)

</details>

<details>
<summary><strong>레벨 4 · 고급 — 구현·설계·실패 처리</strong></summary>

<div id="reading-level-4"></div>

<a id="level-4---advanced"></a>

## 레벨 4 · 고급

[English · same level](../../en/docs/revisions/talk-1.md#user-content-reading-level-4) · [다음 · 발표 자료 2차·비교 사진을 분리한 20장 발표](talk-2.md#user-content-reading-level-4)

<a id="semantic-local-talk-1-level-4"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 필터 비교 연구를 12장 본 발표 600초와 3장 부록으로 설명한 초기 발표 구성입니다. |
| **변경** | 논문의 표·그림을 발표 흐름으로 구성했습니다. 2차에서는 비교 사진과 설명을 나누어 20장으로 바뀝니다. |
| **조건** | assign_folds는 유사 그룹을 같은 외부 fold에 배치하고 fold_split은 남은 영상의 내부 검증을 나눕니다. ball_match_stats는 라벨 크기의 0.5 배 중심 거리로 일대일 매칭합니다.<br>외부 그룹 보존이 내부 그룹 분리까지 보장하지 않습니다. |
| **동작** | 1.<br>이 차수의 변경 설명을 읽고 [발표 7차 PDF](../../%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C/7%EC%B0%A8/%EC%B6%94%EA%B3%84%ED%95%99%EC%88%A0%EB%8C%80%ED%9A%8C_%EC%B5%9C%EC%A2%85%EB%B0%9C%ED%91%9C.pdf)에서 대응하는 발표 흐름을 봅니다. |
| **결과** | 600초는 슬라이드에 배정한 목표 시간입니다.<br>실제 발화 시간이나 발표 평가 점수를 뜻하지 않으므로 리허설에서 확인합니다. |

### LEVEL 4·12장 본 발표와 3장 부록

12장 본 발표와 3장 부록의 변경 경계는 아래 두 조건입니다.

원자료·계산 결과·표시·전달 자료를 구분하며, 직전 비교에서 작은 문장·파일 변화도 확인합니다.

검사기는 JSON과 PPTX 차트의 15 유효자리 및 1·2 자리 표시, 노트/대본 발화 대응을 봅니다.

현재 첨부 최종 발표와 당시 구성의 역할을 구분하고 입력 JSON/자산을 먼저 준비합니다.

| 조건·자료 | 의미와 확인 방법 |
| :---: | :--- |
| <a id="layout18-table-16-row-1"></a> 당시의 대상·조건 | 총 15장 중 앞 12장의 목표 시간 합은 600초, 부록 3장의 배정 시간은 0초입니다.<br>실제 발화 시간이나 발표 점수를 측정한 값은 아닙니다. |
| <a id="layout18-table-16-row-2"></a> 사용·확인·한계 | 검사기는 JSON과 PPTX 차트의 15 유효자리 및 1·2 자리 표시, 노트/대본 발화 대응을 봅니다.<br>현재 첨부 최종 발표와 당시 구성의 역할을 구분하고 입력 JSON/자산을 먼저 준비합니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)

</details>

<details>
<summary><strong>레벨 5 · 전문가 — 근거·프로토콜·한계 검토</strong></summary>

<div id="reading-level-5"></div>

<a id="level-5---expert"></a>

## 레벨 5 · 전문가

[English · same level](../../en/docs/revisions/talk-1.md#user-content-reading-level-5) · [다음 · 발표 자료 2차·비교 사진을 분리한 20장 발표](talk-2.md#user-content-reading-level-5)

<a id="semantic-local-talk-1-level-5"></a>

### LEVEL 5·12장 본 발표와 3장 부록

이 단계의 수락 범위는 해당 자료의 역할과 조건에 한정됩니다.

총 15장 중 앞 12장의 목표 시간 합은 600초, 부록 3장의 배정 시간은 0초입니다.

실제 발화 시간이나 발표 점수를 측정한 값은 아닙니다.

검사기는 JSON과 PPTX 차트의 15 유효자리 및 1·2 자리 표시, 노트/대본 발화 대응을 봅니다.

현재 첨부 최종 발표와 당시 구성의 역할을 구분하고 입력 JSON/자산을 먼저 준비합니다.

독립적인 성능 재현·공개 승인·새 실험 완료로 확대하지 않습니다.

| 조건·자료 | 의미와 확인 방법 |
| :---: | :--- |
| <a id="layout18-table-21-row-1"></a> 당시의 대상·조건 | 총 15장 중 앞 12장의 목표 시간 합은 600초, 부록 3장의 배정 시간은 0초입니다.<br>실제 발화 시간이나 발표 점수를 측정한 값은 아닙니다. |
| <a id="layout18-table-21-row-2"></a> 사용·확인·한계 | 검사기는 JSON과 PPTX 차트의 15 유효자리 및 1·2 자리 표시, 노트/대본 발화 대응을 봅니다.<br>현재 첨부 최종 발표와 당시 구성의 역할을 구분하고 입력 JSON/자산을 먼저 준비합니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)

<!-- reading-levels17:end -->

필터 비교 연구를 12장 본 발표 600초와 3장 부록으로 설명한 초기 발표 구성입니다.

분야: 연구 발표 › 필터 비교의 전달 구성 › 슬라이드·발화·차트·자산

[목적](#purpose) · [기능](#features) · [입출력](#flow) · [구성](#files) · [준비](#setup) · [사용법](#usage) · [결과](#results) · [제약](#limits) · [변경](#changes)

<div id="purpose"></div>

<a id="-이-단계에서-하는-일"></a>

## 연구 목적

아래 20쪽 PDF와 20장 PPTX는 발표자료/최종 폴더의 공개 파일입니다. 두 파일은 각각 발표 7차의 PDF와 PPTX와 바이트가 같습니다.

해당 차수에서 슬라이드 분할·발화 시간·자산의 무엇이 바뀌었는지는 기존 전체 비교와 도구에서 확인할 수 있습니다.

<div id="features"></div>

<a id="-주요-기능과-처리-방식"></a>

## 방법과 구현

| 구성 | 실제 역할 |
| :---: | :--- |
| **연구 이야기** | 자료·그룹 평가→필터→mAP/Strict Acc→잡음·시드→한계 순서로 설명합니다. |
| **발표 분량** | 검사기는 15장, 앞 12장 시간 합계 600초와 부록 0초를 확인합니다. |
| **원정밀도 차트** | 검사기는 JSON 수치와 PPTX 차트의 15 유효자리 및 1·2 자리 표시를 대조합니다. |
| **발화 대응** | 슬라이드 노트와 대본에 같은 발화문이 있는지 확인하는 경로를 포함합니다. |

<div id="flow"></div>

<a id="-입력--처리--출력"></a>

## 입력·처리·출력

| 입력 | 처리 | 출력 |
| :---: | :--- | :--- |
| **원고·결과표** | 슬라이드의 연구 이야기 구성 | 발표 흐름 |
| **슬라이드별 발화·차트** | 시간·원정밀도·노트 대응 | 발표와 대본 |
| **로고·예시 사진** | 배치와 동봉 자산 확인 | 전달할 발표 자료 |

<div id="files"></div>

<a id="-파일과-핵심-처리"></a>

## 파일별 역할

| 파일 | 이용 방법 |
| :--- | :--- |
| **[발표자료/1차/tools/check_presentation.py](../../%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C/1%EC%B0%A8/tools/check_presentation.py)** | 처리 함수와 실행 조건 |
| **[발표자료/최종/추계학술대회_10분발표.pdf](../../%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C/%EC%B5%9C%EC%A2%85/%EC%B6%94%EA%B3%84%ED%95%99%EC%88%A0%EB%8C%80%ED%9A%8C_10%EB%B6%84%EB%B0%9C%ED%91%9C.pdf)** | 전체 원문·도표 읽기 |
| **[발표자료/최종/추계학술대회_10분발표.pptx](../../%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C/%EC%B5%9C%EC%A2%85/%EC%B6%94%EA%B3%84%ED%95%99%EC%88%A0%EB%8C%80%ED%9A%8C_10%EB%B6%84%EB%B0%9C%ED%91%9C.pptx)** | 발표 편집 원본 |

<a id="-함수셀로-찾아가기"></a>

### 관련 함수와 셀

**관련 함수와 셀을 파일별로 정리했습니다.**

실행 전 설정과 호출 순서, 출력 경로를 확인하세요.

| 파일 | 핵심 정의 |
| :--- | :--- |
| **[발표자료/1차/tools/check_presentation.py](../../%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C/1%EC%B0%A8/tools/check_presentation.py)** | 소스: `check` · `read_json` |

<div id="setup"></div>

<a id="️-환경과-설정"></a>

## 실행 환경과 설정

| 항목 | 조건·기본값 |
| :---: | :--- |
| **읽기 도구** | PDF 뷰어·PowerPoint 호환 프로그램 |
| **검사 도구** | Python·Pillow·PPTX ZIP/XML |
| **입력 조건** | content/data·원 자료·차트·사진 manifest와 발표 파일 |

<div id="usage"></div>

<a id="-읽고-활용하는-순서"></a>

## 원고 읽기

1.

이 차수의 변경 설명을 읽고 [발표 7차 PDF](../../%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C/7%EC%B0%A8/%EC%B6%94%EA%B3%84%ED%95%99%EC%88%A0%EB%8C%80%ED%9A%8C_%EC%B5%9C%EC%A2%85%EB%B0%9C%ED%91%9C.pdf)에서 대응하는 발표 흐름을 봅니다.
2. 도입·방법·필터 비교·잡음·한계가 어떤 순서로 전달되는지 확인합니다.
3. PPTX 노트와 완성 대본의 장별 발화를 확인합니다.
4. 검사 도구를 이용하려면 입력 JSON·원자료·발표 파일의 경로를 먼저 준비합니다.

<div id="results"></div>

<a id="-결과를-읽는-방법"></a>

## 결과와 해석

**600초는 슬라이드에 배정한 목표 시간입니다.**

실제 발화 시간이나 발표 평가 점수를 뜻하지 않으므로 리허설에서 확인합니다.

원정밀도 결과와 표시용 차트, 논문에 보고한 범위를 함께 읽습니다. 슬라이드 수가 늘었다고 새 연구 실험이 추가된 것은 아닙니다.

<div id="limits"></div>

<a id="️-알려진-제약과-확인-지점"></a>

## 제약과 확인 사항

| 상황 | 확인할 내용 |
| :---: | :--- |
| **현재 첨부** | 이전 발표 사본을 중복 첨부하지 않고 최종 발표로 연결합니다. |
| **도구 입력** | 공개 검사기 외에 그 차수의 content/data·근거 JSON 등이 필요합니다. |
| **수치 해석** | Strict Acc와 mAP, 일반·잡음·반복 결과를 구분합니다. |

<div id="changes"></div>

<a id="-이전-단계와의-변화"></a>

## 직전 단계와 비교

논문의 표·그림을 발표 흐름으로 구성했습니다. 2차에서는 비교 사진과 설명을 나누어 20장으로 바뀝니다.

[직전 단계 전체 비교·구성](../revision-diffs/talk-1.diff) · [전체 파일 크기·해시](../revision-manifests/talk-1.json)

<details>
<summary><strong>이 단계의 파일 기록과 전체 해시</strong></summary>

아래 내용는 해당 단계가 기록될 당시의 파일 정보입니다. 현재 첨부는 [프로젝트 자료 안내](../PAPERS.md)에서 확인할 수 있습니다.

| 파일 | 종류 | 바이트 | SHA-256 |
| :--- | :--- | ---: | :--- |
| <a id="layout18-table-28-row-1"></a> `발표자료/1차/추계학술대회_10분발표.pdf` | .pdf | 455095 | `38af2a7abe54e010ad98fb3af06c1c6055e48a144c3ffee5a07f48d12a891644` |
| <a id="layout18-table-28-row-2"></a> `발표자료/1차/추계학술대회_10분발표.pptx` | .pptx | 1879971 | `046e20d7ea256844fa4b80b83d317cbe3edfcba95ac157cf35bbeaac911956df` |
| <a id="layout18-table-28-row-3"></a> `원본작업자료/발표자료/1차/.chart-data-AHQFVI/candidate.pptx` | .pptx | 1880011 | `b74ec39288db7fb1c0e8027c8d6cd77f6c56c333fcac633105f95ac2215cb24e` |
| <a id="layout18-table-28-row-4"></a> `원본작업자료/발표자료/1차/.chart-data-KMLEaC/candidate.pptx` | .pptx | 1879923 | `f09ca68bbc1c9da7f8e31f80a871d180f861f0c53c52f3d7f464d351c85d2ede` |
| <a id="layout18-table-28-row-5"></a> `원본작업자료/발표자료/1차/.chart-data-utlr4E/candidate.pptx` | .pptx | 1879940 | `8a580409738abc0f822e85498c34703c816767f3eaae9ef67ebfce867ed55640` |
| <a id="layout18-table-28-row-6"></a> `원본작업자료/발표자료/1차/.chart-data-znEH9j/candidate.pptx` | .pptx | 1879995 | `53e7c7f151b51f71820f3bb9ac72cfd88f7d124433d471379945808fda1efe55` |
| <a id="layout18-table-28-row-7"></a> [원본작업자료/발표자료/1차/work/authoring_adjust.py](../../%EC%9B%90%EB%B3%B8%EC%9E%91%EC%97%85%EC%9E%90%EB%A3%8C/%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C/1%EC%B0%A8/work/authoring_adjust.py) | .py | 992 | `da385a8f2570445735d5ac05dc0042ae97211c53838c5aabff9414c451cf87e5` |
| <a id="layout18-table-28-row-8"></a> `원본작업자료/발표자료/1차/work/before-smoothing-finalized.pptx` | .pptx | 1879940 | `8a580409738abc0f822e85498c34703c816767f3eaae9ef67ebfce867ed55640` |
| <a id="layout18-table-28-row-9"></a> [원본작업자료/발표자료/1차/work/build_presentation.mjs](../../%EC%9B%90%EB%B3%B8%EC%9E%91%EC%97%85%EC%9E%90%EB%A3%8C/%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C/1%EC%B0%A8/work/build_presentation.mjs) | .mjs | 17436 | `d01e71cb8e2d1c179c87c42a8f0aaf6b327451669d7d0909d1b95bca6dc45419` |
| <a id="layout18-table-28-row-10"></a> `원본작업자료/발표자료/1차/work/candidate.pptx` | .pptx | 1870774 | `ff2e96f50d0e1e4f6da42fcb73b462b76f9875e5b1fce3f8aa3ba272fe053806` |
| <a id="layout18-table-28-row-11"></a> `원본작업자료/발표자료/1차/work/initial-finalized.pptx` | .pptx | 1879995 | `53e7c7f151b51f71820f3bb9ac72cfd88f7d124433d471379945808fda1efe55` |
| <a id="layout18-table-28-row-12"></a> [원본작업자료/발표자료/1차/work/prepare_content.py](../../%EC%9B%90%EB%B3%B8%EC%9E%91%EC%97%85%EC%9E%90%EB%A3%8C/%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C/1%EC%B0%A8/work/prepare_content.py) | .py | 16058 | `ba1f5e520953ac71ceba0cab26a539d219f25de244c17c5ccb7dd11054227fb7` |
| <a id="layout18-table-28-row-13"></a> [원본작업자료/발표자료/1차/work/render_final.mjs](../../%EC%9B%90%EB%B3%B8%EC%9E%91%EC%97%85%EC%9E%90%EB%A3%8C/%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C/1%EC%B0%A8/work/render_final.mjs) | .mjs | 1009 | `fe387a9a8c298c3711003fb252e697b32ad7a85ca475b0b55115fff894adb59f` |

</details>

---

[프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md) · [자료 폴더](../../%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C/1%EC%B0%A8) · [발표자료 2차](talk-2.md)

</details>
