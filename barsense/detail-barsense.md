# 🏋️ BarSense

> **바벨에 붙인 센서로 기울기와 반복 횟수를 확인하고, 세트·휴식·운동 기록을 앱에서 관리합니다.**

혼자 바벨 운동을 하면 봉이 기울었는지 알기 어렵고, 운동이 끝난 뒤 횟수와 세트를 다시 적어야 합니다. BarSense는 이 두 가지 불편에서 시작했습니다.

| 2026 | 내용 |
| --- | --- |
| 🏆 **10월 · 상명대학교 창업경진대회 우수상** | 사업 모델과 1차 시제품 발표 · [발표자료](#-창업경진대회--우수상) |
| 🎓 **11월 · SMIRP 학술대회 포스터 전시·발표** | 2차 시제품으로 벤치프레스 기울기 예비 측정 · [포스터와 발표자료](#-smirp-학술대회--포스터-전시와-발표) |

<table>
<tr>
<td align="center" width="1000">
<h3>📄 <a href="./competition-2026/BarSense_창업경진대회_발표자료.pdf">창업경진대회&nbsp;발표자료</a> · <a href="./smirp-2026/BarSense_SMIRP_2026_발표자료.pdf">학술대회&nbsp;발표자료</a> · <a href="./smirp-2026/BarSense_SMIRP_2026_poster.pdf">포스터</a></h3>
<sub>대회마다 실제로 쓴 최종본 PDF</sub>
</td>
</tr>
</table>

<p align="left">
  <img src="./smirp-2026/prototypes.jpg" width="85%" alt="1차 시제품, 2차 시제품, PCB 기판과 앱 화면">
  <br>
  <sub>왼쪽부터 1차 시제품(Arduino 목업) · 2차 시제품(A-M7S) · 직접 설계한 PCB, 그리고 앱 화면</sub>
</p>

---

## 사용 흐름

`바벨에 장치 부착` → `운동 종목 선택` → `기울기·반복 횟수 확인` → `세트 종료` → `횟수 확인·수정` → `휴식·기록 저장`

전문 속도·파워 분석 장비보다, 일반 운동자가 쉽게 쓰는 확인·기록 기능에 초점을 두었습니다.

<p align="left">
  <img src="./app-start.jpg" width="40%" alt="BarSense 운동 시작 화면">
  <img src="./app-finish.jpg" width="40%" alt="BarSense 운동 종료 화면">
</p>

---

## 시제품

### 1차 · Arduino 목업

`MPU-6050` → `Arduino Uno` → `HC-06` → `Android 앱`

센서·LED·LCD를 Arduino Uno에 연결해 스트랩으로 바벨에 고정했습니다. 갤럭시 폰에서 기울기를 실시간으로 확인하고, 운동 선택부터 기록 저장까지 이어지는 흐름을 구현했습니다.

<p align="left">
  <img src="./current-prototype.jpg" width="42%" alt="Arduino Uno 기반 1차 시제품">
  <img src="./bench-focus.jpg" width="42%" alt="1차 시제품 벤치프레스 시연">
</p>

### 2차 · A-M7S

`BMI270` → `ESP32-C3` → `BLE` → `iOS·Android 앱`

1차 목업은 휴대하기에 너무 컸고, HC-06(Bluetooth Classic)은 iPhone과 연결되지 않았습니다. 그래서 ESP32-C3·BMI270 PCB를 KiCad로 직접 설계·제작하고, 3D 프린팅 케이스에 넣어 BLE로 바꿨습니다. 학술대회 예비 측정은 이 2차 시제품과 iPhone 앱으로 진행했습니다.

<p align="left">
  <img src="./compact-concept.png" width="70%" alt="BarSense 소형화 제품 구상">
  <br>
  <sub>최종 제품 구상 · 제작 전 개념 렌더 (실물 사진 아님)</sub>
</p>

---

## 🏆 창업경진대회 · 우수상

**2026학년도 상명대학교 창업경진대회** (2026-10-26 시상)

<p align="left">
  <a href="./competition-2026/BarSense_창업경진대회_발표자료.pdf"><img src="./competition-2026/deck-cover.jpg" width="60%" alt="창업경진대회 발표자료 표지"></a>
  <br>
  <sub>📄 <a href="./competition-2026/BarSense_창업경진대회_발표자료.pdf">발표자료 PDF</a> (본편 27장, 15분 영상 발표에 쓴 최종본) · 이미지를 눌러도 열립니다</sub>
</p>

<p align="left">
  <img src="./competition-2026/award-kimjaehyun.png" width="28%" alt="김재현 수상확인서">
  <img src="./competition-2026/award-leeseungchan.png" width="28%" alt="이승찬 수상확인서">
  <br>
  <sub>팀원 수상확인서 · 김재현, 이승찬 (학번·생년월일 가림)</sub>
</p>

---

## 🎓 SMIRP 학술대회 · 포스터 전시와 발표

**바벨 부착 센서의 벤치프레스 좌우 기울기 측정 예비 검증**

- **포스터 전시 (2026-11-26)** · 천안캠퍼스 한누리관에서 1·2차 시제품, PCB, 앱을 함께 놓고 시연했습니다.
- **발표 (2026-11-29)** · 현장 발표가 영상 제출로 바뀌어 10분 발표 영상을 녹화해 제출했습니다.
- **결과** · 참가자 2명 × 그립 6가지 = 12세트를 잰 결과, 그립에 따른 차이(0.1–0.3°)가 반복마다 생기는 차이(약 0.5°)보다 작아 구분되지 않았습니다. 대신 장착 보정, 기울기 계산, 자동 세트 중단 기준이라는 센서 오차 원인 3가지를 찾았습니다.

<p align="left">
  <a href="./smirp-2026/BarSense_SMIRP_2026_poster.pdf"><img src="./smirp-2026/poster-preview.jpg" width="40%" alt="학술대회 포스터"></a>
  <a href="./smirp-2026/BarSense_SMIRP_2026_발표자료.pdf"><img src="./smirp-2026/deck-cover.jpg" width="48%" alt="학술대회 발표자료 표지"></a>
  <br>
  <sub>📄 <a href="./smirp-2026/BarSense_SMIRP_2026_poster.pdf">포스터 PDF</a> · <a href="./smirp-2026/BarSense_SMIRP_2026_발표자료.pdf">발표자료 PDF</a> (17장, 영상 발표에 쓴 최종본)</sub>
</p>

<p align="left">
  <img src="./smirp-2026/booth-poster.jpg" width="28%" alt="포스터와 시연 테이블">
  <img src="./smirp-2026/demo-explain.jpg" width="28%" alt="방문자에게 센서를 시연하는 모습">
  <img src="./smirp-2026/team-booth.jpg" width="28%" alt="소프트밸런스 팀 부스">
  <br>
  <sub>포스터와 시연 테이블 · 센서 시연 · 팀 부스</sub>
</p>

---

## 팀

| 팀원 | 역할 | 담당 | 창업경진대회 | 학술대회 |
| --- | --- | --- | :-: | :-: |
| **김재현** | 대표 · 소프트웨어 | iOS·Android 앱, 센서 데이터 수신·기록, 운동 흐름 설계, 사업계획서·발표 | ✓ | ✓ |
| **이승찬** | 하드웨어 · 펌웨어 | 센서 결선, 펌웨어 개발, 장치 시험 | ✓ | ✓ |
| **최준수** | QA · 검증 운영 | 기능 시험과 검증 운영 | ✓ | |

창업경진대회는 3명, 학술대회는 김재현·이승찬 2명이 진행했습니다. 학술대회 연구는 지도교수 배동성 교수님의 지도를 받았고, 두 팀원이 예비 측정 참가자로도 참여했습니다.

---

## 검증 현황

| 확인한 것 | 남은 것 |
| --- | --- |
| 1차 목업 ↔ Android 실시간 기울기 연동 | 운동별 반복 횟수 정확도 |
| 운동 선택·세트 종료·휴식·기록 흐름 (iOS·Android) | 오차 원인 개선 후 그립 차이 재측정 |
| 2차 시제품 PCB·케이스 제작, iPhone BLE 연결 | Android ↔ 2차 시제품 실기기 연결 |
| 예비 측정 12세트 기록과 오차 원인 분석 | 배터리·충전, 스트랩 고정, 자동 세트 종료 |

---

## Tech Stack

**App** `Kotlin` `Jetpack Compose` `Swift` `SwiftUI`  
**1차 시제품** `Arduino Uno` `MPU-6050` `HC-06` `Bluetooth Classic`  
**2차 시제품** `ESP32-C3` `BMI270` `BLE` `PlatformIO` `KiCad`

<sub>앱·펌웨어·하드웨어 설계 원본은 비공개 저장소에서 관리합니다.</sub>
