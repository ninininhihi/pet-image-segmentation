# 동물 이미지 Segmentation 챌린지

단국대학교 오픈소스 AI 응용 (2025-2) · 김정현  
**DACON Private 리더보드 2위 · 최종 점수 0.83129**

고양이와 개 사진에서 각 픽셀을 동물, 배경, 경계로 구분하는 프로젝트다. 아래 그림은 왼쪽부터 입력 사진, 정답 마스크, 예측 마스크다.

![세 동물의 입력 사진, 정답 마스크, 예측 마스크 비교](assets/predictions.png)

## 모델과 학습

- Hugging Face의 `facebook/mask2former-swin-large-ade-semantic` 체크포인트를 사용했다.
- 클래스 가중치를 적용한 교차 엔트로피와 Dice 손실을 `0.7 × CE + 1.3 × Dice`로 결합하고 검증 mIoU를 기록했다.
- 추론 시 원본과 좌우 반전 이미지의 출력을 같은 방향으로 맞춰 평균낸 뒤 제출용 마스크를 생성했다.

## 실행

1. [대회 데이터 다운로드 (open.zip, 약 523MB)](https://github.com/ninininhihi/pet-image-segmentation/releases/download/v1.0/open.zip)를 클릭한 뒤, 압축 파일을 그대로 Google Drive의 내 드라이브 최상위 폴더에 올린다.
2. [final.ipynb](final.ipynb)를 Google Colab의 GPU 런타임에서 열고 Drive를 연결한다.
3. 데이터 준비, 학습, 추론 셀을 순서대로 실행한다. 노트북은 `train/images`, `train/trimaps`, `test/images`를 사용한다.
4. 제출 파일은 `/content/competition/submission.csv`, 가중치와 학습 기록은 `/content/competition/output/`에서 확인한다.

수업 베이스 코드의 작성자는 Boeun Kim (Dankook University)이며 원본의 저작권 표기는 노트북에 포함되어 있다. 대회 데이터는 Oxford-IIIT Pet Dataset을 가공한 자료다.
