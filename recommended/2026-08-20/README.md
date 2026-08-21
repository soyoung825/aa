# Daily paper recommendations — 2026-08-20

## 검색 개요

- **연구 날짜**: 2026-08-20 (REQUESTED_DATE 값이 `20206-08-19`로 유효한 `YYYY-MM-DD` 형식이 아니어서 Asia/Seoul 기준 어제 날짜 사용)
- **검색어**: `chest X-ray deep learning multi-institution generalization`
- **실제 검색 창**:
  - 2026-08-20 ~ 2026-08-20 (단일일): 결과 없음
  - 2026-08-14 ~ 2026-08-20 (7일): 결과 없음
  - 2026-07-21 ~ 2026-08-20 (30일): 6건 반환, 그중 3건 채택

## 코호트 개요 (집계 수준만 기술)

- 총 272건, 성별 남녀 각 136건(50:50), 연령 9~87세(평균 약 51.5세)
- 5개 기관(INST01~05, 각 48~62건)과 9개 촬영 장비(DEV01~09)에서 수집되어 기관·장비 간 이질성이 존재
- 촬영 자세는 PA 184건, AP 88건
- 소견 라벨: No Finding 145건이 가장 많고, 나머지는 Infiltration(21), Atelectasis(16), Nodule(7), Fibrosis(6), Effusion(6), Cardiomegaly(5) 등 다양한 단일/복합 소견이 분포
- 판독문 자유서술 텍스트(report_text)와 구조화 소견 라벨이 함께 존재하며, 전 건이 합성(is_synthetic=true) 데이터로 표시됨

## 채택된 논문 (3건)

이 3건은 모두 다기관/다장비 환경에서의 일반화, 또는 판독문(자유서술)과 구조화 라벨 간 관계를 다뤄 우리 코호트 구조와 직접 맞닿아 있습니다.

### 1. CLEAR: an auditable foundation model for radiology grounded in clinical concepts
- Nature Biomedical Engineering, 2026 · https://doi.org/10.1038/s41551-026-01741-4
- 87만 건 이상의 영상-판독문 쌍으로 학습한 개념 기반 파운데이션 모델이 미국·유럽·아시아 4개 외부 데이터셋에서 최고 성능과 해석 가능한 예측을 동시에 제공.
- **관련성**: 우리 코호트도 5개 기관·9개 장비·PA/AP 혼재로 CLEAR가 검증한 다기관 외부 검증 시나리오와 유사한 이질성을 가짐.
- **한계**: 272건 규모로는 CLEAR급 대규모 외부 검증이나 개념 주석 기반 해석가능성 평가를 재현할 수 없음.

### 2. Grounding Radiology Report Findings into Medical Image Segmentation (CF2Seg)
- npj Digital Medicine, 2026 · https://doi.org/10.1038/s41746-026-03051-0
- 판독문 소견 텍스트를 영상과 결합한 CF2Seg가 5.3만 건 다기관 벤치마크에서 분포 변화·주석 부족에도 안정적인 분할 성능을 보임.
- **관련성**: 우리 데이터의 자유서술 판독문 + 구조화 소견 라벨 조합이 CF2Seg가 다루는 입력 구조와 일치.
- **한계**: 픽셀 단위 분할 주석이 없어 분할 정확도 자체는 검증 불가.

### 3. QoQ-Med3: a multimodal reasoning foundation model for clinical analysis
- npj Digital Medicine, 2026 · https://doi.org/10.1038/s41746-026-02945-3
- 공개 데이터만으로 학습한 다중 모달 추론 모델이 held-out 기관 데이터에서 일반화되고 환각률을 44.4% 낮춤.
- **관련성**: 다기관 held-out 전이 평가 틀을 우리 기관 간 성능 편차 점검에 참고 가능.
- **한계**: 단일 모달(흉부 X-ray)만 있어 다중 모달 성능 향상 효과는 검증 불가.

## 공통 비교 축 (Axes)

- **기관 간 일반화**: 여러 기관·장비에서 수집된 데이터에 대한 모델 성능 안정성
- **라벨/판독문 활용**: 구조화 라벨과 자유서술 판독문 간 관계를 학습·검증에 활용하는 방식
- **임상 해석가능성**: 예측 근거를 임상적으로 감사 가능하게 만드는 접근

## 주의사항

본 추천은 자동 검색 결과이며, 실제 임상 적용 전 반드시 담당 의료진의 검토가 필요합니다.
