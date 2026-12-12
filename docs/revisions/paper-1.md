<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="paper-1.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Rating-Aware-Recommendation-Project&amp;view=doc&amp;file=docs%2Frevisions%2Fpaper-1.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="#reading-level-1"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="#reading-level-2"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="#reading-level-3"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="#reading-level-4"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="#reading-level-5"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-1차--평점-기반-추천-원고의-수정-흐름"></a>

# 1차·평점 기반 추천 원고의 수정 흐름

<!-- reading-levels17:start -->

| 읽기 수준 | 설명의 초점 |
| :--- | :--- |
| **[LEVEL 1 · Beginner](#user-content-reading-level-1)** | 목적과 동작부터 |
| **[LEVEL 2 · Explorer](#user-content-reading-level-2)** | 구성과 연결 원리 |
| **[LEVEL 3 · Practitioner](#user-content-reading-level-3)** | 준비·실행·결과 확인 |
| **[LEVEL 4 · Advanced](#user-content-reading-level-4)** | 구현·설계·실패 처리 |
| **[LEVEL 5 · Expert](#user-content-reading-level-5)** | 근거·프로토콜·한계 검토 |

**논문 읽기:** 김희찬·곽윤석·김남기의 논문은 사물인터넷융복합논문지 12(5), 25 –33쪽, 2026.10에 게재되었습니다.

전체 9쪽 게재본은 [공식 KCI 페이지](https://www.kci.go.kr/kciportal/landing/article.kci?arti_id=ART003399306)에서 읽을 수 있습니다.

표지의 DOI는 10.20465/KIOTS.2026.12.5.025이며 온라인 읽기는 KCI로 안내합니다.

**HWP는 기존 투고 원고**입니다.

게재본 PDF는 저장소에 첨부하지 않습니다.

과거 차수의 파일 구성도·해시·쪽 수는 해당 투고 자료의 이력으로 읽어 주세요.

<details open>
<summary><strong>LEVEL 1 · Beginner — 목적과 동작부터</strong></summary>

<a id="reading-level-1"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 1 - Beginner

[이 수준의 프로젝트 전체 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md) · [같은 수준 프로필](https://github.com/PUVKID/PUVKID/blob/main/docs/읽기안내/레벨1.md)

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 06.17·06.22·06.29의 수정본과 영문 원고가 이어진 초기 편집 단계입니다. |
| **변경** | 초기 원고 묶음의 날짜별 문장·표현을 구분합니다.<br>현재 게재본은 공식 페이지로 연결하고 이전 문구는 단계 비교에서 읽습니다. |
| **조건** | 사용자·아이템·평점 기록으로 두 종류의 연결표를 만듭니다.<br>각각 계산한 추천 점수를 정해 둔 비율로 합칩니다.<br>마지막으로 추천 목록에 실제 정답이 얼마나 잘 놓였는지 평가합니다. |
| **동작** | 1.<br>초록에서 전체 상호작용·평점 그래프의 두 경로를 파악합니다. |
| **결과** | 최종 원고는 Ratings2의 24개 조합 중 23개, Ratings5의 24개 조합 전체에서 HiGSP 대비 개선을 보고합니다.<br>데이터셋·지표·평점 임계값별 원고 보고 결과로 읽습니다. |

### LEVEL 1 · 목적과 대상

**이 차수의 목적과 실제 구성**

06.17·06.22·06.29의 수정본과 영문 원고가 이어진 초기 편집 단계입니다.

| 구성 | 실제 역할 |
| :---: | :--- |
| <a id="layout18-table-1-row-1"></a> 초기 주장 비교 | 영문 초록의 five benchmark datasets와 본문의 네 데이터셋 표 등 당시 불일치를 구분합니다. |
| <a id="layout18-table-1-row-2"></a> 편집의 변화 | 한글·영문 표현과 그래프 필터 설명이 단계마다 달라지는 흐름을 비교합니다. |
| <a id="layout18-table-1-row-3"></a> 평점 그래프 | 임계값 2·5 이상인 평가 정보를 이용해 Ratings2·Ratings5를 구성합니다. |
| <a id="layout18-table-1-row-4"></a> 이중 경로 | 기존 전체 상호작용 경로와 평점 정보를 이용한 경로를 결합합니다. |
| <a id="layout18-table-1-row-5"></a> 평가 지표 | F1·MRR·NDCG를 K5·10과 데이터셋별로 나누어 읽습니다. |
| <a id="layout18-table-1-row-6"></a> 기본 결합 | 기본 5:5 비율과 Ratings5의 데이터셋별 예외를 표와 함께 확인합니다. |


같은 물건을 봤다는 사실뿐 아니라 사용자가 몇 점을 줬는지 추천에 반영하는 연구입니다. 예를 들어 낮은 점수와 높은 점수를 모두 같은 선호로 취급하지 않으려는 방법입니다.

평점 임계값·데이터셋·지표마다 개선 정도가 다릅니다.

### LEVEL 1 · 달라진 내용과 차수 관계

**초기 원고 묶음의 날짜별 문장·표현을 구분합니다.**

현재 게재본은 공식 페이지로 연결하고 이전 문구는 단계 비교에서 읽습니다.

[직전 단계 전체 비교·구성](../revision-diffs/paper-1-%EC%97%B4%EB%9E%8C.md) · [전체 파일 크기·해시](../revision-manifests/paper-1.json)

어떤 영화를 봤다고 해서 모두 좋아한 것은 아닐 수 있습니다. 기존의 본 기록과 높은 평점의 기록을 함께 써 추천 점수를 비교합니다. 한쪽을 모두 버리지 않는 이유는 기록이 줄며 정보를 잃을 수 있기 때문입니다.

### LEVEL 1 · 입력과 실행 조건

| 입력 | 처리 | 출력 |
| :--- | :--- | :--- |
| **사용자·아이템 상호작용과 평점** | 전체 상호작용·평점 임계값 그래프 구성 | 두 그래프 경로 |
| **각 그래프** | HiGSP 기반 필터링과 예측값 산출 | 경로별 추천 점수 |
| **두 예측값** | 가중 결합과 상위 K 추천 평가 | F1·MRR·NDCG 비교 |

| 항목 | 조건·기본값 |
| :---: | :--- |
| **데이터셋** | ML-100K·ML-Latest-Small·ML-1M·CiaoDVD |
| **평점 임계값** | 2 또는 5 |
| **평가** | F1·MRR·NDCG, K5·10 |
| **기본 가중치** | HiGSP:제안 경로 5:5·일부 Ratings5 예외 |

사용자·아이템·평점 기록으로 두 종류의 연결표를 만듭니다. 각각 계산한 추천 점수를 정해 둔 비율로 합칩니다. 마지막으로 추천 목록에 실제 정답이 얼마나 잘 놓였는지 평가합니다.

### LEVEL 1 · 처리 절차

1.

초록에서 전체 상호작용·평점 그래프의 두 경로를 파악합니다.
2. 방법의 그래프 필터와 가중 결합식을 읽고 표의 하이퍼파라미터를 확인합니다.
3. 네 데이터셋의 K5·10 결과를 지표별로 비교합니다.
4. 개선한 조합과 ML-1M MRR @10의 예외를 함께 읽고 결합 비율의 영향을 확인합니다.

먼저 공식 게재 페이지를 열고 방법 그림과 결과 표를 읽습니다. 저장소의 HWP는 기존 투고 원고입니다. 현재 게재 논문 PDF를 저장소에서 내려받는 구조는 아닙니다.

### LEVEL 1 · 결과를 확인하는 방법

**최종 원고는 Ratings2의 24개 조합 중 23개, Ratings5의 24개 조합 전체에서 HiGSP 대비 개선을 보고합니다.**

데이터셋·지표·평점 임계값별 원고 보고 결과로 읽습니다.

기본 결합 비율·평점 임계값·데이터셋·지표에 따라 효과가 다릅니다. 전체 사용자에게 추천 품질이 동일하게 좋아진다거나 운영 서비스의 결과로 확대하지 않습니다.

Ratings2는 24개 비교 중 23개, Ratings5는 24개 모두 향상을 보고합니다. 하지만 Ratings2의 ML-1M MRR @10은 0.5603에서 0.5601로 낮아졌습니다.

모든 조건에서 항상 좋아진 방법이라고 설명하지 않습니다.

### LEVEL 1 · 주의할 범위

| 상황 | 확인할 내용 |
| :---: | :--- |
| **자료 범위** | 원고와 도표이며 추천 서비스·실험 코드·원본 사용자 로그는 별도 자료입니다. |
| **개선의 예외** | Ratings2의 ML-1M MRR @10은 감소합니다.<br>모든 지표가 개선됐다고 일반화하지 않습니다. |
| **서지** | 권·호·날짜 자리표시자와 공식 게재 확인은 구분합니다. |

평점을 쓰면 도움이 될 수 있지만 모든 자료·지표에서 같은 효과가 나오는 것은 아닙니다. 실제 사용자 원기록·데이터셋·실행 코드는 공개하지 않습니다. 낮아진 지표도 결과의 일부입니다.

[표·코드·실행 설정·파일 전체 비교를 포함한 공통 상세](#user-content-reading-level-5)


</details>

<details>
<summary><strong>LEVEL 2 · Explorer — 구성과 연결 원리</strong></summary>

<a id="reading-level-2"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 2 - Explorer

[이 수준의 프로젝트 전체 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md) · [같은 수준 프로필](https://github.com/PUVKID/PUVKID/blob/main/docs/읽기안내/레벨2.md)

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 06.17·06.22·06.29의 수정본과 영문 원고가 이어진 초기 편집 단계입니다. |
| **변경** | 초기 원고 묶음의 날짜별 문장·표현을 구분합니다.<br>현재 게재본은 공식 페이지로 연결하고 이전 문구는 단계 비교에서 읽습니다. |
| **조건** | 입력 →상호 작용·평점 그래프 구성 →각각 그래프 필터링 →가중 결합 →추천 순위 평가입니다.<br>기본 결합은5:5이며 일부 Ratings5 설정에는7:3·8:2 예외가 있습니다.<br>비율이 같은 실험끼리 비교했는지 확인합니다. |
| **동작** | 1.<br>초록에서 전체 상호작용·평점 그래프의 두 경로를 파악합니다. |
| **결과** | 최종 원고는 Ratings2의 24개 조합 중 23개, Ratings5의 24개 조합 전체에서 HiGSP 대비 개선을 보고합니다.<br>데이터셋·지표·평점 임계값별 원고 보고 결과로 읽습니다. |

### LEVEL 2 · 목적과 대상

**이 차수의 목적과 실제 구성**

06.17·06.22·06.29의 수정본과 영문 원고가 이어진 초기 편집 단계입니다.

| 구성 | 실제 역할 |
| :---: | :--- |
| <a id="layout18-table-5-row-1"></a> 초기 주장 비교 | 영문 초록의 five benchmark datasets와 본문의 네 데이터셋 표 등 당시 불일치를 구분합니다. |
| <a id="layout18-table-5-row-2"></a> 편집의 변화 | 한글·영문 표현과 그래프 필터 설명이 단계마다 달라지는 흐름을 비교합니다. |
| <a id="layout18-table-5-row-3"></a> 평점 그래프 | 임계값 2·5 이상인 평가 정보를 이용해 Ratings2·Ratings5를 구성합니다. |
| <a id="layout18-table-5-row-4"></a> 이중 경로 | 기존 전체 상호작용 경로와 평점 정보를 이용한 경로를 결합합니다. |
| <a id="layout18-table-5-row-5"></a> 평가 지표 | F1·MRR·NDCG를 K5·10과 데이터셋별로 나누어 읽습니다. |
| <a id="layout18-table-5-row-6"></a> 기본 결합 | 기본 5:5 비율과 Ratings5의 데이터셋별 예외를 표와 함께 확인합니다. |


상호 작용 그래프와 일정 평점 이상인 관계만 남긴 그래프를 각각 처리하고 결과를 가중 결합합니다. 이를 Rating-Aware Graph Filtering으로 설명합니다.

원고의 개정과 새 성능 실험 실행은 별개입니다.

### LEVEL 2 · 달라진 내용과 차수 관계

**초기 원고 묶음의 날짜별 문장·표현을 구분합니다.**

현재 게재본은 공식 페이지로 연결하고 이전 문구는 단계 비교에서 읽습니다.

[직전 단계 전체 비교·구성](../revision-diffs/paper-1-%EC%97%B4%EB%9E%8C.md) · [전체 파일 크기·해시](../revision-manifests/paper-1.json)

상호작용 그래프는 이용자와 아이템의 연결을 나타냅니다. 평점 그래프는 기준 이상 점수의 연결만 남깁니다. 두 그래프를 각각 필터링한 뒤 합쳐 선호 정보를 추천에 반영합니다.

### LEVEL 2 · 입력과 실행 조건

| 입력 | 처리 | 출력 |
| :--- | :--- | :--- |
| **사용자·아이템 상호작용과 평점** | 전체 상호작용·평점 임계값 그래프 구성 | 두 그래프 경로 |
| **각 그래프** | HiGSP 기반 필터링과 예측값 산출 | 경로별 추천 점수 |
| **두 예측값** | 가중 결합과 상위 K 추천 평가 | F1·MRR·NDCG 비교 |

| 항목 | 조건·기본값 |
| :---: | :--- |
| **데이터셋** | ML-100K·ML-Latest-Small·ML-1M·CiaoDVD |
| **평점 임계값** | 2 또는 5 |
| **평가** | F1·MRR·NDCG, K5·10 |
| **기본 가중치** | HiGSP:제안 경로 5:5·일부 Ratings5 예외 |

입력 →상호 작용·평점 그래프 구성 →각각 그래프 필터링 →가중 결합 →추천 순위 평가입니다. 기본 결합은5:5이며 일부 Ratings5 설정에는7:3·8:2 예외가 있습니다.

비율이 같은 실험끼리 비교했는지 확인합니다.

### LEVEL 2 · 처리 절차

1.

초록에서 전체 상호작용·평점 그래프의 두 경로를 파악합니다.
2. 방법의 그래프 필터와 가중 결합식을 읽고 표의 하이퍼파라미터를 확인합니다.
3. 네 데이터셋의 K5·10 결과를 지표별로 비교합니다.
4. 개선한 조합과 ML-1M MRR @10의 예외를 함께 읽고 결합 비율의 영향을 확인합니다.

네 데이터셋의 결과 표를 같은 지표끼리 비교합니다. F1은 추천의 적중과 정답 포함, MRR은 정답 순위, NDCG는 순위별 관련 도를 봅니다. 추천 5개와 10개의 결과도 분리합니다.

### LEVEL 2 · 결과를 확인하는 방법

**최종 원고는 Ratings2의 24개 조합 중 23개, Ratings5의 24개 조합 전체에서 HiGSP 대비 개선을 보고합니다.**

데이터셋·지표·평점 임계값별 원고 보고 결과로 읽습니다.

기본 결합 비율·평점 임계값·데이터셋·지표에 따라 효과가 다릅니다. 전체 사용자에게 추천 품질이 동일하게 좋아진다거나 운영 서비스의 결과로 확대하지 않습니다.

MRR·F1·NDCG는 다른 평가이므로 일부 개선만으로 전부 우수하다고 보지 않습니다. CiaoDVD MRR @5의 0.0133 →0.0155는 상대 16.54% 향상입니다.

원점수의 작은 크기도 함께 읽습니다.

### LEVEL 2 · 주의할 범위

| 상황 | 확인할 내용 |
| :---: | :--- |
| **자료 범위** | 원고와 도표이며 추천 서비스·실험 코드·원본 사용자 로그는 별도 자료입니다. |
| **개선의 예외** | Ratings2의 ML-1M MRR @10은 감소합니다.<br>모든 지표가 개선됐다고 일반화하지 않습니다. |
| **서지** | 권·호·날짜 자리표시자와 공식 게재 확인은 구분합니다. |

자료·임계값·가중치·K가 달라지면 비교 의미가 달라집니다. 큰 상대 향상률도 작은 원점수의 변화일 수 있습니다. 원고 단계의 개정을 새로운 성능 실험으로 세지 않습니다.

[표·코드·실행 설정·파일 전체 비교를 포함한 공통 상세](#user-content-reading-level-5)


</details>

<details>
<summary><strong>LEVEL 3 · Practitioner — 준비·실행·결과 확인</strong></summary>

<a id="reading-level-3"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 3 - Practitioner

[이 수준의 프로젝트 전체 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md) · [같은 수준 프로필](https://github.com/PUVKID/PUVKID/blob/main/docs/읽기안내/레벨3.md)

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 06.17·06.22·06.29의 수정본과 영문 원고가 이어진 초기 편집 단계입니다. |
| **변경** | 초기 원고 묶음의 날짜별 문장·표현을 구분합니다.<br>현재 게재본은 공식 페이지로 연결하고 이전 문구는 단계 비교에서 읽습니다. |
| **조건** | ML-100K·ML-Latest-Small·ML-1M·CiaoDVD의 자료 조건을 확인합니다.<br>Ratings5의 ML-Latest-Small은7:3, ML-1M은8:2이며 기본은5:5입니다.<br>임계값 차이와 가중치 차이를 함께 기록해야 합니다. |
| **동작** | 1.<br>초록에서 전체 상호작용·평점 그래프의 두 경로를 파악합니다. |
| **결과** | 최종 원고는 Ratings2의 24개 조합 중 23개, Ratings5의 24개 조합 전체에서 HiGSP 대비 개선을 보고합니다.<br>데이터셋·지표·평점 임계값별 원고 보고 결과로 읽습니다. |

### LEVEL 3 · 목적과 대상

**이 차수의 목적과 실제 구성**

06.17·06.22·06.29의 수정본과 영문 원고가 이어진 초기 편집 단계입니다.

| 구성 | 실제 역할 |
| :---: | :--- |
| <a id="layout18-table-9-row-1"></a> 초기 주장 비교 | 영문 초록의 five benchmark datasets와 본문의 네 데이터셋 표 등 당시 불일치를 구분합니다. |
| <a id="layout18-table-9-row-2"></a> 편집의 변화 | 한글·영문 표현과 그래프 필터 설명이 단계마다 달라지는 흐름을 비교합니다. |
| <a id="layout18-table-9-row-3"></a> 평점 그래프 | 임계값 2·5 이상인 평가 정보를 이용해 Ratings2·Ratings5를 구성합니다. |
| <a id="layout18-table-9-row-4"></a> 이중 경로 | 기존 전체 상호작용 경로와 평점 정보를 이용한 경로를 결합합니다. |
| <a id="layout18-table-9-row-5"></a> 평가 지표 | F1·MRR·NDCG를 K5·10과 데이터셋별로 나누어 읽습니다. |
| <a id="layout18-table-9-row-6"></a> 기본 결합 | 기본 5:5 비율과 Ratings5의 데이터셋별 예외를 표와 함께 확인합니다. |


공개 원고의 수식·설정·결과표를 대조하는 연구 자료입니다. 실행 코드와 분할 목록은 제공하지 않습니다. 동일 수치의 재실행에 필요한 입력이 있는지 먼저 확인하고 논문 보고값을 새 실측으로 적지 않습니다.

### LEVEL 3 · 달라진 내용과 차수 관계

**초기 원고 묶음의 날짜별 문장·표현을 구분합니다.**

현재 게재본은 공식 페이지로 연결하고 이전 문구는 단계 비교에서 읽습니다.

[직전 단계 전체 비교·구성](../revision-diffs/paper-1-%EC%97%B4%EB%9E%8C.md) · [전체 파일 크기·해시](../revision-manifests/paper-1.json)

Ratings2는 2 이상, Ratings5는 5 이상의 관측 상호 작용을 추가 그래프에 남깁니다. 이를 추천 결과의 점수 임계값으로 읽지 않습니다. 후보 선택 기준과 추천 평가 기준을 구분하세요.

### LEVEL 3 · 입력과 실행 조건

| 입력 | 처리 | 출력 |
| :--- | :--- | :--- |
| **사용자·아이템 상호작용과 평점** | 전체 상호작용·평점 임계값 그래프 구성 | 두 그래프 경로 |
| **각 그래프** | HiGSP 기반 필터링과 예측값 산출 | 경로별 추천 점수 |
| **두 예측값** | 가중 결합과 상위 K 추천 평가 | F1·MRR·NDCG 비교 |

| 항목 | 조건·기본값 |
| :---: | :--- |
| **데이터셋** | ML-100K·ML-Latest-Small·ML-1M·CiaoDVD |
| **평점 임계값** | 2 또는 5 |
| **평가** | F1·MRR·NDCG, K5·10 |
| **기본 가중치** | HiGSP:제안 경로 5:5·일부 Ratings5 예외 |

ML-100K·ML-Latest-Small·ML-1M·CiaoDVD의 자료 조건을 확인합니다. Ratings5의 ML-Latest-Small은7:3, ML-1M은8:2이며 기본은5:5입니다.

임계값 차이와 가중치 차이를 함께 기록해야 합니다.

### LEVEL 3 · 처리 절차

1.

초록에서 전체 상호작용·평점 그래프의 두 경로를 파악합니다.
2. 방법의 그래프 필터와 가중 결합식을 읽고 표의 하이퍼파라미터를 확인합니다.
3. 네 데이터셋의 K5·10 결과를 지표별로 비교합니다.
4. 개선한 조합과 ML-1M MRR @10의 예외를 함께 읽고 결합 비율의 영향을 확인합니다.

원고의 수식 →자료 통계 →분할 설명 →결합 비율 →F1/MRR/NDCG 표 순서로 대조합니다. 코드나 분할 목록이 없으므로 그대로 재실행했다고 할 수 없습니다.

기존 문서 차수의 원고 변화는 전체 비교에서 확인합니다.

### LEVEL 3 · 결과를 확인하는 방법

**최종 원고는 Ratings2의 24개 조합 중 23개, Ratings5의 24개 조합 전체에서 HiGSP 대비 개선을 보고합니다.**

데이터셋·지표·평점 임계값별 원고 보고 결과로 읽습니다.

기본 결합 비율·평점 임계값·데이터셋·지표에 따라 효과가 다릅니다. 전체 사용자에게 추천 품질이 동일하게 좋아진다거나 운영 서비스의 결과로 확대하지 않습니다.

저 장 보고값을 그대로 확인하고 절대 차이와 상대 변화율을 나누세요. CiaoDVD의 0.0022 증가와 16.54%는 같은 차이의 다른 표현입니다. Ratings2와 5중 어느 쪽이 좋은지도 K와 지표에 따라 달라집니다.

### LEVEL 3 · 주의할 범위

| 상황 | 확인할 내용 |
| :---: | :--- |
| **자료 범위** | 원고와 도표이며 추천 서비스·실험 코드·원본 사용자 로그는 별도 자료입니다. |
| **개선의 예외** | Ratings2의 ML-1M MRR @10은 감소합니다.<br>모든 지표가 개선됐다고 일반화하지 않습니다. |
| **서지** | 권·호·날짜 자리표시자와 공식 게재 확인은 구분합니다. |

재실행 필수 입력 부재, 분할 계보 미공개, 조건별 예외를 기록합니다. 제시되지 않은 신뢰구간·검정·운영 성능을 추가하지 않습니다. 현재 게재 링크와 과거 자료 목록도 구분합니다.

[표·코드·실행 설정·파일 전체 비교를 포함한 공통 상세](#user-content-reading-level-5)


</details>

<details>
<summary><strong>LEVEL 4 · Advanced — 구현·설계·실패 처리</strong></summary>

<a id="reading-level-4"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 4 - Advanced

[이 수준의 프로젝트 전체 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md) · [같은 수준 프로필](https://github.com/PUVKID/PUVKID/blob/main/docs/읽기안내/레벨4.md)

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 06.17·06.22·06.29의 수정본과 영문 원고가 이어진 초기 편집 단계입니다. |
| **변경** | 초기 원고 묶음의 날짜별 문장·표현을 구분합니다.<br>현재 게재본은 공식 페이지로 연결하고 이전 문구는 단계 비교에서 읽습니다. |
| **조건** | 두 인접행렬에 독립 필터를 적용한 뒤 출력을 결합합니다.<br>결과 표의 차이는 그래프 구성과 결합 가중치의 결합 효과일 수 있습니다.<br>모델 식·데이터 분할·평가 cutoff가 같다는 근거를 원고에서 확인합니다. |
| **동작** | 1.<br>초록에서 전체 상호작용·평점 그래프의 두 경로를 파악합니다. |
| **결과** | 최종 원고는 Ratings2의 24개 조합 중 23개, Ratings5의 24개 조합 전체에서 HiGSP 대비 개선을 보고합니다.<br>데이터셋·지표·평점 임계값별 원고 보고 결과로 읽습니다. |

### LEVEL 4 · 목적과 대상

**이 차수의 목적과 실제 구성**

06.17·06.22·06.29의 수정본과 영문 원고가 이어진 초기 편집 단계입니다.

| 구성 | 실제 역할 |
| :---: | :--- |
| <a id="layout18-table-13-row-1"></a> 초기 주장 비교 | 영문 초록의 five benchmark datasets와 본문의 네 데이터셋 표 등 당시 불일치를 구분합니다. |
| <a id="layout18-table-13-row-2"></a> 편집의 변화 | 한글·영문 표현과 그래프 필터 설명이 단계마다 달라지는 흐름을 비교합니다. |
| <a id="layout18-table-13-row-3"></a> 평점 그래프 | 임계값 2·5 이상인 평가 정보를 이용해 Ratings2·Ratings5를 구성합니다. |
| <a id="layout18-table-13-row-4"></a> 이중 경로 | 기존 전체 상호작용 경로와 평점 정보를 이용한 경로를 결합합니다. |
| <a id="layout18-table-13-row-5"></a> 평가 지표 | F1·MRR·NDCG를 K5·10과 데이터셋별로 나누어 읽습니다. |
| <a id="layout18-table-13-row-6"></a> 기본 결합 | 기본 5:5 비율과 Ratings5의 데이터셋별 예외를 표와 함께 확인합니다. |


상호작용을 모두 버리지 않으면서 평점 기반 선택 정보를 추가하는 이중 그래프 설계입니다. 임계값·결합 가중치와 데이터셋이 동시에 비교 조건에 들어갑니다. 평점 활용 자체의 효과를 단일 설정의 개선으로 일반화하지 않습니다.

### LEVEL 4 · 달라진 내용과 차수 관계

**초기 원고 묶음의 날짜별 문장·표현을 구분합니다.**

현재 게재본은 공식 페이지로 연결하고 이전 문구는 단계 비교에서 읽습니다.

[직전 단계 전체 비교·구성](../revision-diffs/paper-1-%EC%97%B4%EB%9E%8C.md) · [전체 파일 크기·해시](../revision-manifests/paper-1.json)

평점 임계값은 추가 그래프의 인접행렬을 구성하는 기준입니다. 기존 그래프는 낮은 평점 관계를 제거할 때 생길 정보 손실을 줄이는 통로입니다. 두 필터 출력의 가중 결합은 정보 선택과 보존의 트레이드오프입니다.

### LEVEL 4 · 입력과 실행 조건

| 입력 | 처리 | 출력 |
| :--- | :--- | :--- |
| **사용자·아이템 상호작용과 평점** | 전체 상호작용·평점 임계값 그래프 구성 | 두 그래프 경로 |
| **각 그래프** | HiGSP 기반 필터링과 예측값 산출 | 경로별 추천 점수 |
| **두 예측값** | 가중 결합과 상위 K 추천 평가 | F1·MRR·NDCG 비교 |

| 항목 | 조건·기본값 |
| :---: | :--- |
| **데이터셋** | ML-100K·ML-Latest-Small·ML-1M·CiaoDVD |
| **평점 임계값** | 2 또는 5 |
| **평가** | F1·MRR·NDCG, K5·10 |
| **기본 가중치** | HiGSP:제안 경로 5:5·일부 Ratings5 예외 |

두 인접행렬에 독립 필터를 적용한 뒤 출력을 결합합니다. 결과 표의 차이는 그래프 구성과 결합 가중치의 결합 효과일 수 있습니다. 모델 식·데이터 분할·평가 cutoff가 같다는 근거를 원고에서 확인합니다.

### LEVEL 4 · 처리 절차

1.

초록에서 전체 상호작용·평점 그래프의 두 경로를 파악합니다.
2. 방법의 그래프 필터와 가중 결합식을 읽고 표의 하이퍼파라미터를 확인합니다.
3. 네 데이터셋의 K5·10 결과를 지표별로 비교합니다.
4. 개선한 조합과 ML-1M MRR @10의 예외를 함께 읽고 결합 비율의 영향을 확인합니다.

재현 설계에서는 관측 상호 작용과 평점 전처리, 분할, 필터·가중치, cutoff를 고정해야 합니다. 현재 공개 자료로 실행 계보를 전부 검증할 수는 없습니다.

보고 표의 열화·작은 차이도 함께 유지합니다.

### LEVEL 4 · 결과를 확인하는 방법

**최종 원고는 Ratings2의 24개 조합 중 23개, Ratings5의 24개 조합 전체에서 HiGSP 대비 개선을 보고합니다.**

데이터셋·지표·평점 임계값별 원고 보고 결과로 읽습니다.

기본 결합 비율·평점 임계값·데이터셋·지표에 따라 효과가 다릅니다. 전체 사용자에게 추천 품질이 동일하게 좋아진다거나 운영 서비스의 결과로 확대하지 않습니다.

Ratings2의 ML-1M 열화와 작은 개선을 유지합니다. CiaoDVD는 K5에서 Ratings5 가, K10에서는 Ratings2가 더 나은 지표가 있어 임계값 하나가 일관되게 우월하지 않습니다.

가중치 예외도 해석에 포함합니다.

### LEVEL 4 · 주의할 범위

| 상황 | 확인할 내용 |
| :---: | :--- |
| **자료 범위** | 원고와 도표이며 추천 서비스·실험 코드·원본 사용자 로그는 별도 자료입니다. |
| **개선의 예외** | Ratings2의 ML-1M MRR @10은 감소합니다.<br>모든 지표가 개선됐다고 일반화하지 않습니다. |
| **서지** | 권·호·날짜 자리표시자와 공식 게재 확인은 구분합니다. |

평점 희소화와 기존 정보 보존의 균형은 데이터에 의존합니다. 서로 다른 가중치로 얻은 결과를 임계값 하나의 효과로 설명하지 않습니다. 미공개 분할·실행 정보가 일반화와 독립 재현을 제한합니다.

[표·코드·실행 설정·파일 전체 비교를 포함한 공통 상세](#user-content-reading-level-5)


</details>

<details>
<summary><strong>LEVEL 5 · Expert — 근거·프로토콜·한계 검토</strong></summary>

<a id="reading-level-5"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 5 - Expert

[전문가 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md) · [같은 수준 프로필](https://github.com/PUVKID/PUVKID/blob/main/docs/읽기안내/레벨5.md)

**기존 전체 상세** — 다음 본문은 이 차수의 원래 방법·조건·결과·실패·한계와 전체 비교입니다. 위 수준의 설명에 필요한 공통 근거도 모두 여기서 확인할 수 있습니다.
<!-- reading-levels17:end -->

06.17·06.22·06.29의 수정본과 영문 원고가 이어진 초기 편집 단계입니다.

분야: 추천 시스템 › 그래프 신호 처리 › 평점 기반 이중 그래프 필터

[목적](#purpose) · [기능](#features) · [입출력](#flow) · [구성](#files) · [준비](#setup) · [사용법](#usage) · [결과](#results) · [제약](#limits) · [변경](#changes)

<a name="purpose"></a>

<a id="-이-단계에서-하는-일"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 연구 목적

**이 연구는 평점을 단순 상호작용으로 축약하지 않고 추천에 활용합니다.**

평점 정보를 반영했을 때 추천 점수가 어떻게 달라지는지 비교합니다.

원고 단계의 수정과 새 성능 실험 실행은 구분해 설명합니다.

<a name="features"></a>

<a id="-주요-기능과-처리-방식"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 방법과 구현

| 구성 | 실제 역할 |
| :---: | :--- |
| <a id="layout18-table-17-row-1"></a> 초기 주장 비교 | 영문 초록의 five benchmark datasets와 본문의 네 데이터셋 표 등 당시 불일치를 구분합니다. |
| <a id="layout18-table-17-row-2"></a> 편집의 변화 | 한글·영문 표현과 그래프 필터 설명이 단계마다 달라지는 흐름을 비교합니다. |
| <a id="layout18-table-17-row-3"></a> 평점 그래프 | 임계값 2·5 이상인 평가 정보를 이용해 Ratings2·Ratings5를 구성합니다. |
| <a id="layout18-table-17-row-4"></a> 이중 경로 | 기존 전체 상호작용 경로와 평점 정보를 이용한 경로를 결합합니다. |
| <a id="layout18-table-17-row-5"></a> 평가 지표 | F1·MRR·NDCG를 K5·10과 데이터셋별로 나누어 읽습니다. |
| <a id="layout18-table-17-row-6"></a> 기본 결합 | 기본 5:5 비율과 Ratings5의 데이터셋별 예외를 표와 함께 확인합니다. |


<a name="flow"></a>

<a id="-입력--처리--출력"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 입력·처리·출력

| 입력 | 처리 | 출력 |
| :--- | :--- | :--- |
| **사용자·아이템 상호작용과 평점** | 전체 상호작용·평점 임계값 그래프 구성 | 두 그래프 경로 |
| **각 그래프** | HiGSP 기반 필터링과 예측값 산출 | 경로별 추천 점수 |
| **두 예측값** | 가중 결합과 상위 K 추천 평가 | F1·MRR·NDCG 비교 |

<a name="files"></a>

<a id="-파일과-핵심-처리"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 파일별 역할

| 파일 | 이용 방법 |
| :---: | :--- |
| **[공식 게재 페이지](https://www.kci.go.kr/kciportal/landing/article.kci?arti_id=ART003399306)** | 전체 원문·도표 읽기 |
| **[게재 논문 읽기](https://www.kci.go.kr/kciportal/landing/article.kci?arti_id=ART003399306)** | 기존 투고 원고 편집본 |

<a name="setup"></a>

<a id="️-환경과-설정"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 실행 환경과 설정

| 항목 | 조건·기본값 |
| :---: | :--- |
| **데이터셋** | ML-100K·ML-Latest-Small·ML-1M·CiaoDVD |
| **평점 임계값** | 2 또는 5 |
| **평가** | F1·MRR·NDCG, K5·10 |
| **기본 가중치** | HiGSP:제안 경로 5:5·일부 Ratings5 예외 |

<a name="usage"></a>

<a id="-읽고-활용하는-순서"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 원고 읽기

1.

초록에서 전체 상호작용·평점 그래프의 두 경로를 파악합니다.
2. 방법의 그래프 필터와 가중 결합식을 읽고 표의 하이퍼파라미터를 확인합니다.
3. 네 데이터셋의 K5·10 결과를 지표별로 비교합니다.
4. 개선한 조합과 ML-1M MRR @10의 예외를 함께 읽고 결합 비율의 영향을 확인합니다.

<a name="results"></a>

<a id="-결과를-읽는-방법"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 결과와 해석

**최종 원고는 Ratings2의 24개 조합 중 23개, Ratings5의 24개 조합 전체에서 HiGSP 대비 개선을 보고합니다.**

데이터셋·지표·평점 임계값별 원고 보고 결과로 읽습니다.

기본 결합 비율·평점 임계값·데이터셋·지표에 따라 효과가 다릅니다. 전체 사용자에게 추천 품질이 동일하게 좋아진다거나 운영 서비스의 결과로 확대하지 않습니다.

<a name="limits"></a>

<a id="️-알려진-제약과-확인-지점"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 제약과 확인 사항

| 상황 | 확인할 내용 |
| :---: | :--- |
| **자료 범위** | 원고와 도표이며 추천 서비스·실험 코드·원본 사용자 로그는 별도 자료입니다. |
| **개선의 예외** | Ratings2의 ML-1M MRR @10은 감소합니다.<br>모든 지표가 개선됐다고 일반화하지 않습니다. |
| **서지** | 권·호·날짜 자리표시자와 공식 게재 확인은 구분합니다. |

<a name="changes"></a>

<a id="-이전-단계와의-변화"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 직전 단계와 비교

**초기 원고 묶음의 날짜별 문장·표현을 구분합니다.**

현재 게재본은 공식 페이지로 연결하고 이전 문구는 단계 비교에서 읽습니다.

[직전 단계 전체 비교·구성](../revision-diffs/paper-1-%EC%97%B4%EB%9E%8C.md) · [전체 파일 크기·해시](../revision-manifests/paper-1.json)

<details>
<summary><strong>이 단계의 파일 기록과 전체 해시</strong></summary>

아래 내용는 해당 단계가 기록될 당시의 파일 정보입니다. 현재 첨부는 [프로젝트 자료 안내](../PAPERS.md)에서 확인할 수 있습니다.

| 파일 | 종류 | 바이트 | SHA-256 |
| :--- | :--- | ---: | :--- |
| <a id="layout18-table-22-row-1"></a> `원고단계/1차/06.17_원고.pdf` | .pdf | 990860 | `2cbeeb844d29e0b2ff9678e53af9e125ddac87f5cdc44262e984203891afa99f` |
| <a id="layout18-table-22-row-2"></a> `원고단계/1차/06.29_영문_원고.pdf` | .pdf | 390409 | `5ffd68fd8e8cffa632d2f9ec30cdb96481f26507ae54110076fc3bd1f1645b71` |
| <a id="layout18-table-22-row-3"></a> [게재 논문 읽기](https://www.kci.go.kr/kciportal/landing/article.kci?arti_id=ART003399306) | .hwp | 1359360 | `76d62566214e255710bfcd65a195238fc8d06fafa56be8245c0ef391ba724752` |
| <a id="layout18-table-22-row-4"></a> [게재 논문 읽기](https://www.kci.go.kr/kciportal/landing/article.kci?arti_id=ART003399306) | .hwp | 858112 | `884e8c7373aa44f1cdf2bb7327bfd4132414e6f18a33f589dc1f9735a7c60656` |
| <a id="layout18-table-22-row-5"></a> [게재 논문 읽기](https://www.kci.go.kr/kciportal/landing/article.kci?arti_id=ART003399306) (이전 기록의 원고 명: 원고 단계/1차/mainDocument-1[26M-07-082]-Original_1.hwp) | .hwp | 262144 | `c0c6ed9a59d60c7687e4a91d028e05f53f9e19738ad34ddb3ce168f387f0d982` |
| <a id="layout18-table-22-row-6"></a> [게재 논문 읽기](https://www.kci.go.kr/kciportal/landing/article.kci?arti_id=ART003399306) | .hwp | 286208 | `a7a1c23e62df80ee179f456186ff2ccf0b412f79c90dd7b68566ed572c34545d` |
| <a id="layout18-table-22-row-7"></a> [게재 논문 읽기](https://www.kci.go.kr/kciportal/landing/article.kci?arti_id=ART003399306) | .hwp | 282624 | `dc3b2ed80ba74003b4cfa57ed5e23be51e1d77a522579b5278b579d1d914e481` |
| <a id="layout18-table-22-row-8"></a> [게재 논문 읽기](https://www.kci.go.kr/kciportal/landing/article.kci?arti_id=ART003399306) | .hwp | 125440 | `78222e462610a4f63ad57ce96eab1ca7f386ad30334bcca2276b604c8f14cfdb` |
| <a id="layout18-table-22-row-9"></a> `원고단계/관련문서/1차/희찬이 형 논문 그림/논문 그림.pptx` | .pptx | 406977 | `9836bb2573d21d417a08edcedffeccc617b49d40e083b3295da9144a781111e7` |
| <a id="layout18-table-22-row-10"></a> [원고단계/1차/그림/논문 그림.pptx](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/1%EC%B0%A8/%EA%B7%B8%EB%A6%BC/%E1%84%82%E1%85%A9%E1%86%AB%E1%84%86%E1%85%AE%E1%86%AB%20%E1%84%80%E1%85%B3%E1%84%85%E1%85%B5%E1%86%B7.pptx) | .pptx | 406977 | `9836bb2573d21d417a08edcedffeccc617b49d40e083b3295da9144a781111e7` |
| <a id="layout18-table-22-row-11"></a> [원고단계/1차/그림/그림 1.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/1%EC%B0%A8/%EA%B7%B8%EB%A6%BC/%EA%B7%B8%EB%A6%BC1.png) | .png | 21190 | `97d5f42dcb92f7f411a0d0f4e75872e7e12c7cab4143ba8e4676054f4b61d87b` |
| <a id="layout18-table-22-row-12"></a> [원고단계/1차/그림/그림 10.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/1%EC%B0%A8/%EA%B7%B8%EB%A6%BC/%EA%B7%B8%EB%A6%BC10.png) | .png | 110487 | `4a518bc608a8351006efa09285f7958d0b1cf186cd82bfcf756c807ce3c93ccf` |
| <a id="layout18-table-22-row-13"></a> [원고단계/1차/그림/그림 2.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/1%EC%B0%A8/%EA%B7%B8%EB%A6%BC/%EA%B7%B8%EB%A6%BC2.png) | .png | 226711 | `102a5875e58a27da7dcefe30d6046471b2734321b437cc8e5fdd12067bcadd00` |
| <a id="layout18-table-22-row-14"></a> [원고단계/1차/그림/그림 3.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/1%EC%B0%A8/%EA%B7%B8%EB%A6%BC/%EA%B7%B8%EB%A6%BC3.png) | .png | 107576 | `6692573be67dd04dd92ffef7a8e996d99e1e04d3317cf9b86d40a8c66eaff1b5` |
| <a id="layout18-table-22-row-15"></a> [원고단계/1차/그림/그림 4.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/1%EC%B0%A8/%EA%B7%B8%EB%A6%BC/%EA%B7%B8%EB%A6%BC4.png) | .png | 37464 | `2759ef8c71dc5aaa26a4ee5d2829f6f4ff36cd94a7b8320829c14a8b544be05d` |
| <a id="layout18-table-22-row-16"></a> [원고단계/1차/그림/그림 5.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/1%EC%B0%A8/%EA%B7%B8%EB%A6%BC/%EA%B7%B8%EB%A6%BC5.png) | .png | 18109 | `31fc8d8ab585cedfd7d7f6ddc3b624040cc9701a3ed3915a57e1dc0b633a1d7d` |
| <a id="layout18-table-22-row-17"></a> [원고단계/1차/그림/그림 6.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/1%EC%B0%A8/%EA%B7%B8%EB%A6%BC/%EA%B7%B8%EB%A6%BC6.png) | .png | 59047 | `17398d61ac5be83e00b3ade53a4e9e90ee6fd3e3b13d251d222f6e57b2b59955` |
| <a id="layout18-table-22-row-18"></a> [원고단계/1차/그림/그림 7.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/1%EC%B0%A8/%EA%B7%B8%EB%A6%BC/%EA%B7%B8%EB%A6%BC7.png) | .png | 95822 | `55a6fde9d752c09c3693e066559db00beff6867e382bb154b22b67f972d1be48` |
| <a id="layout18-table-22-row-19"></a> [원고단계/1차/그림/그림 8.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/1%EC%B0%A8/%EA%B7%B8%EB%A6%BC/%EA%B7%B8%EB%A6%BC8.png) | .png | 112486 | `0a7b6f63201f8da42861f28d1c40c44689e10eb9d2511e65c9c8dc0222e8b649` |
| <a id="layout18-table-22-row-20"></a> [원고단계/1차/그림/그림 9.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/1%EC%B0%A8/%EA%B7%B8%EB%A6%BC/%EA%B7%B8%EB%A6%BC9.png) | .png | 143451 | `65c4b6c50432d9bd3d94542a8d2e4e27d538795caf31e3c508afc449dc3951bd` |


</details>

---

[프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md) · [자료 폴더](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/1%EC%B0%A8) · [2차 원고](paper-2.md)

</details>

