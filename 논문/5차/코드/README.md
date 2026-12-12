<!-- ky-reader:start -->
<p align="center"><a href="../../../README.md"><img src="../../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="README.md">한국어</a> &nbsp; · &nbsp; <a href="../../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Ball-Defect-Detection-Project&amp;view=doc&amp;file=%EB%85%BC%EB%AC%B8%2F5%EC%B0%A8%2F%EC%BD%94%EB%93%9C%2FREADME.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-논문5차코드"></a>

# 논문/5차/코드

<!-- reading-levels17:start -->
<details>
<summary><strong>읽기 수준 선택</strong></summary>

| 레벨 | 읽는 목적 |
| :---: | :--- |
| **[LEVEL 1 - Beginner](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)** | 목적과 입력·출력을 쉬운 말로 이해하기 |
| **[LEVEL 2 - Explorer](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)** | 주요 기능과 전체 처리 흐름 살펴보기 |
| **[LEVEL 3 - Practitioner](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)** | 설정·실행 순서와 결과 확인하기 |
| **[LEVEL 4 - Advanced](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)** | 구현 선택과 조건·한계 비교하기 |
| **[LEVEL 5 - Expert](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)** | 세부 근거와 재현 조건 검토하기 |

</details>
<!-- reading-levels17:end -->

보존된 결과표와 노트북을 논문용 도표·참조 코드·전달 패키지로 구성한 단계입니다. 모델을 다시 학습하는 경로와 저장 결과를 다시 그리는 경로를 분리합니다.

| 주요 구성 | 내용 |
| :---: | :--- |
| <a id="layout18-table-1-row-1"></a> 논문 그림 | paper_filter_figures.py가 단일·복합·잡음 CSV에서 3개 논문용 그림을 구성합니다. |
| <a id="layout18-table-1-row-2"></a> 스타일 함수 | reference_plot_style.py가 글꼴·색·막대·레이블·이웃 텍스트 배치를 공통 처리합니다. |
| <a id="layout18-table-1-row-3"></a> 결과 재렌더 | render_saved_figures.py가 저장 JSON·CSV와 참조 노트북의 그림 함수를 이용합니다. |
| <a id="layout18-table-1-row-4"></a> 입력 연결 | 재작성한 그림에 사용한 원자료 SHA를 기록하는 처리를 포함합니다. |


<a id="-이용-순서"></a>

<img src="../../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 이용 순서

1.

각 스크립트가 읽는 CSV/JSON과 결과 폴더를 먼저 확인합니다.
2. 참조 스타일의 글꼴·레이블·색 설정과 실제 파일 경로를 준비합니다.
3. 논문용 3개 그림 또는 저장 결과 전체 재렌더 중 목적에 맞는 스크립트를 선택합니다.
4. 출력 그림의 값·조건명·표시 자릿수를 입력 표와 대조합니다.

| 차수·단계 | 주요 내용 | 자료 | 직전 비교 |
| :--- | :--- | :---: | :---: |
| **[논문 5차 · 재구성 패키지](../../../docs/revisions/paper-5.md)** | <a id="layout18-table-2-row-1-field-1"></a>보존된 결과표와 노트북을 논문용 도표·참조 코드·전달 패키지로 구성한 단계입니다.<br>모델을 다시 학습하는 경로와 저장 결과를 다시 그리는 경로를 분리합니다. | [폴더](.) | [전체 비교](../../../docs/revision-diffs/paper-5-%EC%97%B4%EB%9E%8C.md) |


[프로젝트](../../../README.md) · [전체 차수](../../../docs/REVISION_INDEX.md)
