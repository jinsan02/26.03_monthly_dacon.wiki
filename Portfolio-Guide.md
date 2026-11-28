# 구조물 안정성 물리 추론 · 설계와 검증

## 데이터 구조

구조물별 Front와 Top → 모델 버전 → 예측 → 평가 분할별 점수. 이 그림은 기능을 설명하는 논리 데이터 구조입니다.

```mermaid
flowchart LR
    N0["구조물별 Front와 Top"] --> N1["모델 버전"] --> N2["예측"] --> N3["평가 분할별 점수"]
```

## 데이터 흐름

```mermaid
flowchart LR
    N0["두 시점 이미지"] --> N1["백본별 특징"] --> N2["예측 결합"] --> N3["제출 결과"]
```

정면과 위쪽 시점으로 구조물 정보를 읽습니다. v22는 CNN과 Transformer의 특징을 결합하며, 버전별 점수는 공개·비공개 평가로 나누어 읽습니다.

## 어디서 확인할 수 있나

| 단계 | 구현·기록 |
|---|---|
| 단일 백본 | [train_scripts/train_v17_0_151.py](https://github.com/jinsan02/26.03_monthly_dacon/blob/fe6a94b0755cad5e5573ec15f9a363f175415aca/train_scripts/train_v17_0_151.py) |
| 하이브리드 | [train_scripts/train_v22_0_129.py](https://github.com/jinsan02/26.03_monthly_dacon/blob/fe6a94b0755cad5e5573ec15f9a363f175415aca/train_scripts/train_v22_0_129.py) |
| 고해상도 비교 | [train_scripts/train_v24.py](https://github.com/jinsan02/26.03_monthly_dacon/blob/fe6a94b0755cad5e5573ec15f9a363f175415aca/train_scripts/train_v24.py) |

## 검증 결과와 범위

v22는 데이터 50% 공개 평가에서 0.01295·13위, 전체 비공개 평가에서 0.02982·최종 40위였습니다.

[기존 상세 문서](https://github.com/jinsan02/26.03_monthly_dacon/blob/fe6a94b0755cad5e5573ec15f9a363f175415aca/README.md)

## 결과를 다시 확인하는 방법

버전별 점수는 같은 평가 분할끼리 비교합니다. v22 공개 점수와 비공개 점수를 한 분할에서의 개선 폭처럼 계산하지 않습니다.
