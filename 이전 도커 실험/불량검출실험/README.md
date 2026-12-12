<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="README.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Ball-Defect-Detection-Project&amp;view=doc&amp;file=%EC%9D%B4%EC%A0%84+%EB%8F%84%EC%BB%A4+%EC%8B%A4%ED%97%98%2F%EB%B6%88%EB%9F%89%EA%B2%80%EC%B6%9C%EC%8B%A4%ED%97%98%2FREADME.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-이전-도커-실험불량검출실험"></a>

# 이전 도커 실험/불량검출실험

<!-- reading-levels17:start -->
<details>
<summary><strong>읽기 수준 선택</strong></summary>

| 레벨 | 읽는 목적 |
| :---: | :--- |
| **[LEVEL 1 - Beginner](../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)** | 목적과 입력·출력을 쉬운 말로 이해하기 |
| **[LEVEL 2 - Explorer](../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)** | 주요 기능과 전체 처리 흐름 살펴보기 |
| **[LEVEL 3 - Practitioner](../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)** | 설정·실행 순서와 결과 확인하기 |
| **[LEVEL 4 - Advanced](../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)** | 구현 선택과 조건·한계 비교하기 |
| **[LEVEL 5 - Expert](../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)** | 세부 근거와 재현 조건 검토하기 |

</details>
<!-- reading-levels17:end -->

**단일·복합 필터 실험의 이전 노트북과 저장된 CSV·JSON·그래프를 함께 읽는 자료입니다.** 결과표를 확인하는 경로와 새 학습을 수행하는 경로를 나누어 사용합니다.

| 주요 구성 | 내용 |
| :---: | :--- |
| **결과 원자료** | results_summary·sweep·반복 결과와 표에서 조건과 지표를 확인합니다. |
| **필터 비교** | 단일 10 종과 복합 5 종을 원본 기준과 비교한 결과가 연결됩니다. |
| **표와 그림 대응** | 원래 정밀도 CSV/JSON과 표시용 반올림 그래프를 구분합니다. |
| **코드 연결** | 이전 노트북의 설정·캐시·출력과 최종 노트북의 변화를 비교합니다. |

<a id="-이용-순서"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 이용 순서

1.

보관된 결과 폴더에서 표와 요약 JSON의 조건 명을 먼저 확인합니다.
2. 일반·잡음·반복 실험을 나누고 단일 시드와 평균·표준편차를 구분합니다.
3. 그래프 숫자와 원정밀도 표를 대조할 때 반올림 자리수를 확인합니다.
4. 코드의 입력·캐시·출력 설정을 읽은 뒤 필요한 자료만 활용합니다.

| 차수·단계 | 주요 내용 | 자료 | 직전 비교 |
| :--- | :--- | :---: | :---: |
| **[이전 도커 실험·기존 결과표](../../docs/revisions/legacy.md)** | <a id="layout18-table-2-row-1-field-1"></a>단일·복합 필터 실험의 이전 노트북과 저장된 CSV·JSON·그래프를 함께 읽는 자료입니다.<br>결과표를 확인하는 경로와 새 학습을 수행하는 경로를 나누어 사용합니다. | [폴더](.) | [전체 비교](../../docs/revision-diffs/legacy-%EC%97%B4%EB%9E%8C.md) |


[프로젝트](../../README.md) · [전체 차수](../../docs/REVISION_INDEX.md)
