# TensorFlow를 사용한 숫자 인식 앱 (2024-11-26~2024-11-28)
## UML
https://github.com/Lee-HS357/Myproject/issues/12
## 프로젝트 목표 및 설명
### 데이터 수집 및 전처리
* MNIST 데이터셋을 사용하여 0~9 숫자 학습.
* 입력 이미지를 28x28 크기로 변환하고 흑백 스케일링 적용.
### 모델 학습
* CNN 기반 MNIST 모델을 사용해 TensorFlow Lite로 변환.
* 정확도 98% 이상의 학습된 mnist.tflite 모델 사용.
### 모델 테스트 및 평가
* 사용자가 숫자를 그린 후 "인식하기" 버튼을 눌러 예측.
* AsyncTask를 사용해 UI 성능 저하 방지.
* 테스트 결과 95% 이상의 정확도를 보임.
### 모델 개선
* 모델을 MobileNet 등으로 변경하여 성능 향상 가능.
* 사용자 데이터 저장 후 추가 학습을 통해 더 정교한 모델 구축 가능.

## 담당 업무
* 데이터셋 정리 및 모델 학습 
* 앱 디자인 및 개발

## 코드
* XML https://github.com/Lee-HS357/Myproject/issues/9
* 메인 JAVA 코드 https://github.com/Lee-HS357/Myproject/issues/11
* 캔버스 코드 https://github.com/Lee-HS357/Myproject/issues/10