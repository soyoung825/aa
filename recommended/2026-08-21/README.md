# Daily Paper Recommendations — 2026-08-21

## 검색 정보

- **연구 기준일**: 2026-08-21 (Asia/Seoul 기준 어제)
- **실제 검색 창**: 2026-08-21 단일일 → 결과 없음 → 2026-08-15~2026-08-21(7일) → 결과 없음 → **2026-07-23~2026-08-21 (30일)**에서 채택
- **검색 쿼리**: `chest X-ray deep learning classification` (1차, 11건 확보), 보강 쿼리 `chest radiograph thoracic disease AI diagnostic performance` (2차, 중복 확인용)

## 코호트 요약 (환자 단위 값 제외, 집계만)

- 총 272건의 흉부 X-ray 검사, 고유 환자 153명 (남 136 / 여 136, 평균 연령 남 48.7세·여 54.3세)
- 5개 기관(INST01–05, 48–62건), 9종 장비(DEV01–09, 15–40건)에서 수집
- 촬영 자세: PA 184건, AP 88건
- 소견 라벨: No Finding 145건(약 53%)이 압도적, 그 외 Infiltration(21), Atelectasis(16), Nodule(7), Fibrosis(6), Effusion(6), Cardiomegaly(5), Pneumothorax(5) 등 저빈도 소견이 롱테일 형태로 분포하며 다중 라벨 조합도 다수 존재
- 전체 레코드는 `is_synthetic = true`로 합성 데이터임을 표시

이 코호트는 (1) 다기관·다장비 이질성, (2) No Finding 편중 + 저빈도 소견 롱테일이라는 두 가지 특징을 가진 전형적 흉부 X-ray 분류 데이터셋입니다.

## 선정 축 (Axes)

- **기관 간 일반화**: 여러 기관/장비에서 수집된 데이터에 대해 모델·판독 성능이 얼마나 안정적으로 유지되는지
- **저빈도 소견의 성능 저하**: No Finding 편중 상황에서 드문 이상 소견에 대한 정밀도/재현율 저하 문제
- **리포트 기반 병변 위치화 및 실효성**: 자유 텍스트 판독문을 활용한 병변 위치 추정, AI 보조가 실제 판독 시간·정확도에 미치는 영향

## 선정 논문

### 1. Grounding Radiology Report Findings into Medical Image Segmentation (CF2Seg)
- **venue/source**: npj Digital Medicine / OpenAlex
- **axes**: 기관 간 일반화, 리포트 기반 병변 위치화
- **선정 이유**: 우리 코호트처럼 다기관·다장비 흉부 X-ray에 대해 판독문 소견 텍스트만으로 병변 위치를 학습하는 프레임워크를 53,386건 규모의 다기관 벤치마크로 검증했습니다. 분포 변화(distribution shift)에 대한 안정성 평가가 우리 데이터의 기관/장비 이질성 문제와 직접 맞물립니다.
- **우리 데이터가 뒷받침하는 것**: 5개 기관, 9종 장비, PA/AP 혼재라는 이질적 촬영 조건.
- **확인할 수 없는 것**: 픽셀 단위 분할 정답이 없어 분할 정확도 자체는 검증 불가.
- 링크: https://doi.org/10.1038/s41746-026-03051-0

### 2. Multicenter evaluation of four large language models for automated spine imaging diagnosis
- **venue/source**: npj Digital Medicine / OpenAlex
- **axes**: 기관 간 일반화, 저빈도 소견의 성능 저하
- **선정 이유**: 3개 기관, 20,277건의 판독문을 이용해 4종 LLM의 진단 성능과 기관 간 재현성을 비교했으며, 저빈도 질환에서 정밀도가 19–42%p 하락하는 롱테일 문제를 정량적으로 보여줍니다. 우리 코호트의 No Finding 편중(53%) 및 저빈도 소견(Pneumothorax, Nodule 등 각 4~7건) 분포와 구조적으로 유사한 문제 설정입니다.
- **우리 데이터가 뒷받침하는 것**: 극단적인 클래스 불균형과 다기관 수집 구조.
- **확인할 수 없는 것**: 척추 영상 판독문 기반 연구이므로 흉부 X-ray 영상 자체의 진단 성능에 대한 직접 근거는 아님.
- 링크: https://doi.org/10.1038/s41746-026-03133-z

### 3. A foundation model for acute abdomen diagnosis stratification and triage on noncontrast computed tomography (AbdomenNet)
- **venue/source**: Nature Communications / OpenAlex
- **axes**: 기관 간 일반화, 리더 스터디 기반 실효성
- **선정 이유**: 3개 외부 코호트(2528명) 검증과 다중 판독자 교차 리더 스터디를 통해 AI 보조가 판독 정확도(AUROC 0.812→0.924)와 판독 시간(−52.5초/건)에 미치는 실질적 영향을 정량화했습니다. 우리도 다기관 흉부 X-ray에 AI 보조 도입을 검토한다면 유사한 외부 검증·리더 스터디 설계가 필요합니다.
- **우리 데이터가 뒷받침하는 것**: 다기관 검증이 필요한 임상 배치 시나리오라는 구조적 유사성.
- **확인할 수 없는 것**: 복부 CT 대상 연구로 흉부 X-ray 소견에 대한 성능 근거는 아님.
- 링크: https://doi.org/10.1038/s41467-026-76634-w

## 검토 안내

위 추천은 자동 검색·요약 결과이며, **반드시 담당 임상의의 검토를 거쳐야 합니다.** 각 논문의 관련성 판단은 코호트 수준 집계에 근거한 것으로, 실제 임상 적용 전 원문 확인과 전문가 평가가 필요합니다.
