# Revision 2 · Ranking evaluation settings

[Project overview](../../README.md) · [한국어](../../../docs/revisions/paper-2.md)

[1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5)

<div id="reading-level-1"></div>

## LEVEL 1 · Beginner

This revision explains how using ratings in a second graph changes which items a recommendation list puts near the top.

[Same level in Korean](../../../docs/revisions/paper-2.md#user-content-reading-level-1) · [Previous · Revision 1 early drafts](paper-1.md#user-content-reading-level-1) · [Next · Revision 3 journal-format editing](paper-3.md#user-content-reading-level-1)

<div id="reading-level-2"></div>

## LEVEL 2 · Explorer

The two graph paths produce scores that are combined before ranking items. Ratings2 and Ratings5 denote rating thresholds of 2 and 5.

[Same level in Korean](../../../docs/revisions/paper-2.md#user-content-reading-level-2) · [Previous · Revision 1 early drafts](paper-1.md#user-content-reading-level-2) · [Next · Revision 3 journal-format editing](paper-3.md#user-content-reading-level-2)

<div id="reading-level-3"></div>

## LEVEL 3 · Practitioner

Compare F1, MRR and NDCG at K = 5 and 10 for ML-100K, ML-Latest-Small, ML-1M and CiaoDVD. These are ranking evaluations.

[Same level in Korean](../../../docs/revisions/paper-2.md#user-content-reading-level-3) · [Previous · Revision 1 early drafts](paper-1.md#user-content-reading-level-3) · [Next · Revision 3 journal-format editing](paper-3.md#user-content-reading-level-3)

<div id="reading-level-4"></div>

## LEVEL 4 · Advanced

The default baseline-to-proposed score mix is 5:5. In Ratings5, the manuscript records 7:3 for ML-Latest-Small and 8:2 for ML-1M. Compare the threshold and the weights together.

[Same level in Korean](../../../docs/revisions/paper-2.md#user-content-reading-level-4) · [Previous · Revision 1 early drafts](paper-1.md#user-content-reading-level-4) · [Next · Revision 3 journal-format editing](paper-3.md#user-content-reading-level-4)

<div id="reading-level-5"></div>

## LEVEL 5 · Expert

Ratings2 ML-1M MRR at K = 10 drops from 0.5603 to 0.5601. The stronger threshold depends on the cutoff and metric.

The comparison notes give CiaoDVD MRR at K = 5 as 0.0133 before and 0.0155 after the change. The absolute gain is 0.0022 and the relative increase is 16.54% for that dataset, metric and cutoff.

[Same level in Korean](../../../docs/revisions/paper-2.md#user-content-reading-level-5) · [Previous · Revision 1 early drafts](paper-1.md#user-content-reading-level-5) · [Next · Revision 3 journal-format editing](paper-3.md#user-content-reading-level-5)
