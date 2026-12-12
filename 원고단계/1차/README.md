<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="README.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Rating-Aware-Recommendation-Project&amp;view=doc&amp;file=%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84%2F1%EC%B0%A8%2FREADME.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-원고단계1차"></a>

# 원고 단계/1차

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

**논문 읽기:** 김희찬·곽윤석·김남기의 논문은 사물인터넷융복합논문지 12(5), 25 –33쪽, 2026.10에 게재되었습니다.

전체 9쪽 게재본은 [공식 KCI 페이지](https://www.kci.go.kr/kciportal/landing/article.kci?arti_id=ART003399306)에서 읽을 수 있습니다.

표지의 DOI는 10.20465/KIOTS.2026.12.5.025이며 온라인 읽기는 KCI로 안내합니다.

**HWP는 기존 투고 원고**입니다.

게재본 PDF는 저장소에 첨부하지 않습니다.

과거 차수의 파일 구성도·해시·쪽 수는 해당 투고 자료의 이력으로 읽어 주세요.
<!-- reading-levels17:end -->

06.17·06.22·06.29의 수정본과 영문 원고가 이어진 초기 편집 단계입니다.

| 주요 구성 | 내용 |
| :---: | :--- |
| <a id="layout18-table-1-row-1"></a> 초기 주장 비교 | 영문 초록의 five benchmark datasets와 본문의 네 데이터셋 표 등 당시 불일치를 구분합니다. |
| <a id="layout18-table-1-row-2"></a> 편집의 변화 | 한글·영문 표현과 그래프 필터 설명이 단계마다 달라지는 흐름을 비교합니다. |
| <a id="layout18-table-1-row-3"></a> 평점 그래프 | 임계값 2·5 이상인 평가 정보를 이용해 Ratings2·Ratings5를 구성합니다. |
| <a id="layout18-table-1-row-4"></a> 이중 경로 | 기존 전체 상호작용 경로와 평점 정보를 이용한 경로를 결합합니다. |
| <a id="layout18-table-1-row-5"></a> 평가 지표 | F1·MRR·NDCG를 K5·10과 데이터셋별로 나누어 읽습니다. |
| <a id="layout18-table-1-row-6"></a> 기본 결합 | 기본 5:5 비율과 Ratings5의 데이터셋별 예외를 표와 함께 확인합니다. |


<a id="-이용-순서"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 이용 순서

1.

초록에서 전체 상호작용·평점 그래프의 두 경로를 파악합니다.
2. 방법의 그래프 필터와 가중 결합식을 읽고 표의 하이퍼파라미터를 확인합니다.
3. 네 데이터셋의 K5·10 결과를 지표별로 비교합니다.
4. 개선한 조합과 ML-1M MRR @10의 예외를 함께 읽고 결합 비율의 영향을 확인합니다.

| 차수·단계 | 주요 내용 | 자료 | 직전 비교 |
| :--- | :--- | :---: | :---: |
| **[1차 · 06.17/06.22/06.29 원고 묶음](../../docs/revisions/paper-1.md)** | 06.17·06.22·06.29의 수정본과 영문 원고가 이어진 초기 편집 단계입니다. | [폴더](.) | [전체 비교](../../docs/revision-diffs/paper-1-%EC%97%B4%EB%9E%8C.md) |

[프로젝트](../../README.md) · [전체 차수](../../docs/REVISION_INDEX.md)
