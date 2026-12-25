<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Rating-Aware-Recommendation-Project&view=level&level=2)

**Reading levels** · [1 Beginner](level1.md) · **2 Explorer** · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Rating-Aware Recommendation · Level 2 — Explorer

**The graph links users and items.**

Rating thresholds select edges for a second graph. The two filters contribute separate scores.

[Full project guide](../../README.md) · [Korean level 2](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)

## From two graphs to one ranking

| Input | Role in ranking |
| --- | --- |
| Interaction graph | Represents the recorded user–item interactions. |
| Rating-threshold graph | Retains interactions that satisfy the chosen threshold, 2 in Ratings2 or 5 in Ratings5. |
| Combined score | Weights the outputs of the two filters before ranking candidate items. |

The threshold changes which interactions appear in the rating graph. The combination weight controls how much its filtered score contributes.

## Stages at this reading level

- [Revision 1 · Early manuscript sequence](../revisions/paper-1.md#user-content-reading-level-2)
- [Revision 2 · Ranking evaluation settings](../revisions/paper-2.md#user-content-reading-level-2)
- [Revision 3 · Journal-format editing](../revisions/paper-3.md#user-content-reading-level-2)
- [Final submission · Ranking results and the published paper](../revisions/final.md#user-content-reading-level-2)
