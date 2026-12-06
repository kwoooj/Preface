<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png" />
  <img src="assets/logo-light.png" width="300" alt="preface" />
</picture>

<br /><br />

**상상 말고, 내 3D 얼굴을 원하는 대로.**

휴대폰 영상 47초로 내 3D 얼굴을 만들고,<br />
원하는 부위를 원하는 만큼 바꿔 보는 성형 시뮬레이션 서비스

[🎬 소개 영상](https://www.youtube.com/watch?v=zGFnitcoZGc)

🏆 **SSAFY 15기 자율 프로젝트 대전 2반 1등** &nbsp;·&nbsp; 🥈 **SSAFY 15기 전시발표회 발표 부문 2등**

<sub>SSAFY 15기 자율 프로젝트 · 7인 · 2026.10 ~ 11</sub>

[주요 기능](#-주요-기능) &nbsp;·&nbsp; [담당 역할](#-담당-역할) &nbsp;·&nbsp; [트러블슈팅](#-트러블슈팅) &nbsp;·&nbsp; [기술](#-기술) &nbsp;·&nbsp; [팀](#-팀)

</div>

> [!NOTE]
> **이 저장소에는 코드가 없습니다.** 사업화를 준비하고 있어 코드는 비공개로 두고, 서비스 소개와 제 작업만 정리했습니다.

<br />

## ✨ 주요 기능

<table>
  <tr>
    <td align="center"><img src="assets/features/feature-capture.gif" width="380" alt="3D 얼굴 만들기" /><br /><b>3D 얼굴 만들기</b><br /><sub>휴대폰 하나로 내 3D 얼굴</sub></td>
    <td align="center"><img src="assets/features/feature-simulation.gif" width="380" alt="성형 시뮬레이션" /><br /><b>성형 시뮬레이션</b><br /><sub>원하는 부위를 원하는 만큼</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/features/feature-ai-consult.gif" width="380" alt="AI 상담실장" /><br /><b>AI 상담실장</b><br /><sub>AI가 바꿀 부위를 제안</sub></td>
    <td align="center"><img src="assets/features/feature-expression.gif" width="380" alt="표정 트래킹" /><br /><b>표정 트래킹</b><br /><sub>내 표정을 그대로</sub></td>
  </tr>
</table>
<sub>※ 화면 속 얼굴은 실제 사람 대신 AI 휴먼 얼굴로 바꾼 이미지입니다.</sub>

<br />

## 🙋 담당 역할

영상을 3D 얼굴로 만드는 과정과 얼굴 편집, 표정 트래킹, 서비스 화면 디자인과 구현을 맡았습니다.

| 영역 | 한 일 |
|---|---|
| **3D 얼굴 복원**<br /><sub>AI · 3D</sub> | 사진 1장으로 만들던 데모를 여러 각도 사진으로 복원하도록 바꾸는 PoC를 개발해 GPU 워커에 이식<br />프레임 추출 → 카메라 위치 계산(COLMAP SfM) → 3D 모델(GNM) 맞춤 → 텍스처 → GLB 저장<br />회전 부족이나 측면 누락은 모델링 전에 잡아 재촬영을 안내 |
| **웹 촬영**<br /><sub>FE · AI</sub> | 녹화하면서 각도와 휴대폰 자이로 값을 함께 기록하고 이 값으로 3D에 쓸 프레임을 선택 |
| **얼굴 편집**<br /><sub>3D · FE</sub> | 코, 쌍꺼풀 높이·트임, 광대·볼살·턱끝·사각턱 슬라이더<br />브라우저와 GPU 워커가 같은 편집 코드를 써서 화면과 서버 결과가 일치 |
| **표정 트래킹**<br /><sub>AI · FE · BE</sub> | 웹캠 표정을 내 3D 모델에 실시간 반영 (웹 · GPU 워커 · 백엔드)<br />표정 변형 데이터(리그)는 모델을 만들 때 미리 생성하고 브라우저는 받아서 적용만 함<br />프레임당 58 → 15.8 ms |
| **서비스 화면**<br /><sub>FE · 디자인</sub> | 메인 · 작업실 · 편집실 화면 디자인과 구현, 다크 모드<br />촬영 순서를 알려 주는 가이드 영상 제작 |

<br />

## 🔧 트러블슈팅

해결한 문제 세 가지입니다. 전후 비교는 모두 같은 입력으로 했습니다.

| | 문제 | 원인 | 해결 | 결과 |
|---|---|---|---|---|
| [01](#01-옆에서-보면-눈은-꺼지고-코는-튀어나옴) | 옆모습이 실제와 다름 | 깊이를 AI 추정 점에만 의존 | 깊이는 실제 측정한 점으로 | 앞뒤 오차 **2.94 → 1.74 %IOD** |
| [02](#02-옆모습이-빠진-채-3d가-만들어짐) | 옆모습이 빠진 3D | 사진을 시간 간격으로 뽑음 | 각도 기준으로 뽑기 | 측면 사진 **녹화당 14 → 23장** |
| [03](#03-표정-트래킹에서-얼굴이-일그러지고-화면이-끊김) | 표정 트래킹이 일그러지고 끊김 | 미끄러지는 윤곽 점, 매 프레임 7만 정점 계산 | 윤곽 점 제외, 세분화 전 피부에서 계산 후 옮기기 | 프레임당 **58 → 15.8 ms** |

<details>
<summary><b>읽기 전에: 3D 얼굴을 만드는 과정과 용어</b></summary>
<br />

영상에서 사진(프레임)을 뽑고 → 여러 사진에 함께 찍힌 지점을 맞춰 카메라 위치와 3D 점을 계산하고(SfM) → 3D 모델을 그 점과 사진에 맞춘 뒤(형상 단계) → 피부 텍스처를 입혀 저장합니다.

| 용어 | 뜻 |
|---|---|
| MediaPipe 얼굴 점 | AI가 사진마다 찍는 얼굴 점 468개. 어느 점이 눈이고 코인지 알 수 있지만, 점을 놓는 위치에 AI의 버릇이 있음 |
| SfM 점 | 여러 사진에서 같은 지점을 맞춰 계산한 3D 위치. 실제로 측정한 깊이 |
| 등록 | SfM이 그 사진을 찍은 카메라 위치를 찾은 것. 등록된 사진만 3D에 쓰임 |
| %IOD | 두 눈꼬리 사이 거리를 100으로 둔 길이. 얼굴 크기가 달라도 비교할 수 있음 |
| 정답 표면 | 촬영 1건을 계산하는 데 1시간 가까이 걸리는 정밀 복원 결과. 서비스에는 못 쓰고 채점에만 사용 |
| 법선 | 표면이 바라보는 방향. 빛과 음영을 그릴 때 쓰임 |
| 세분화 | 눈을 섬세하게 편집하려고 피부를 잘게 나눈 것(약 7만 정점) |

</details>

---

### 01. 옆에서 보면 눈은 꺼지고 코는 튀어나옴

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/troubleshooting/ts1-depth-dark.png" />
  <img src="assets/troubleshooting/ts1-depth-light.png" width="100%" alt="옆모습 깊이 오차의 원인과 결과" />
</picture>

#### 문제 상황
만든 3D 얼굴을 옆에서 보면 눈두덩과 눈 밑은 실제보다 뒤로 꺼지고 콧대와 코끝은 앞으로 튀어나왔습니다. 성형 결과를 미리 보는 서비스라 처음 모양이 틀리면 편집 결과도 믿을 수 없습니다.

#### 원인
- 얼굴의 앞뒤 깊이를 MediaPipe 얼굴 점에만 의존했습니다. AI가 사진마다 점을 놓는 버릇이 깊이에 그대로 남아 부위마다 다른 방향으로 치우쳤습니다. (MediaPipe 점 자체의 치우침. +는 실제보다 뒤, −는 앞: 눈두덩 +4.2, 광대 +6.8, 코끝 −5.2 %IOD)
- 3D 모델의 위치와 각도도 같은 점에 맞췄습니다. 그래서 얼굴 모양을 고쳐도 모델 전체가 실제보다 약 1.5 %IOD 뒤로 밀리고 2~3° 숙여져 있었습니다.

#### 해결
- MediaPipe 점은 눈 · 코 같은 부위를 구분하는 데만 씀
- 깊이와 3D 모델의 위치 · 각도는 SfM 점으로 정함

<details>
<summary>해결 과정 자세히 (6단계)</summary>
<br />

1. **세부 맞춤 단계(마지막 미세 조정)에서 MediaPipe 깊이 제거**<br />
   코끝은 나아졌지만 눈 주변은 그대로였습니다. 눈 깊이는 그 앞 단계에서 이미 정해지고 있었습니다.
2. **깊이 계산에 쓸 사진을 6가지 방식으로 바꿔 보기**<br />
   MediaPipe 점의 깊이는 여러 사진에 찍힌 점을 합쳐 계산합니다. 어떤 각도의 사진을 쓰느냐가 문제인지 보려고 사진 고르는 방식을 6가지로 바꿨지만 오차는 그대로였습니다. 사진 선택이 아니라 AI가 점을 놓는 버릇 자체가 원인이었습니다.
3. **앞 단계(얼굴 전체 형태를 맞추는 단계)에서도 MediaPipe 깊이 제거**<br />
   눈 주변은 나아졌지만 콧대가 더 꺼졌습니다. 깊이 정보가 아예 없으면 모양이 평균 얼굴로 돌아가서 대신할 깊이가 필요했습니다.
4. **SfM 점으로 피부를 앞뒤로 당기기**<br />
   당기는 힘을 키워도 오차가 남았습니다. 확인해 보니 계산을 반복할 때마다 3D 모델의 위치와 각도가 다시 MediaPipe 점 기준으로 돌아가고 있었고, 이것이 핵심 원인이었습니다.
5. **사진 속 얼굴 옆선에 맞추는 방법과 비교**<br />
   코끝은 좋아졌지만 눈 사이 오목한 부분은 옆선에 드러나지 않아 쓰지 않았습니다.
6. **역할 분리** (채택)<br />
   MediaPipe 점은 눈 · 코 같은 부위를 구분하는 데만 쓰고, 깊이와 3D 모델의 위치 · 각도는 SfM 점으로 정했습니다.

</details>

#### 결과
- 정답 표면과의 앞뒤 오차 **2.94 → 1.74 %IOD**
- 눈두덩 +3.4 → 0.0, 눈 밑 +4.2 → +0.7, 콧대 −1.7 → +0.2 %IOD
- 아래눈꺼풀 오차가 시험 녹화 6건 모두 줄어 이 방식을 서비스 기본값으로 적용

---

### 02. 옆모습이 빠진 채 3D가 만들어짐

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/troubleshooting/ts2-angle-dark.png" />
  <img src="assets/troubleshooting/ts2-angle-light.png" width="100%" alt="옆모습 누락의 원인과 해결, 결과" />
</picture>

#### 문제 상황
옆모습이 빠진 3D가 성공으로 처리되거나, GPU 작업이 끝까지 돈 뒤에야 실패했습니다.

#### 원인
- 3D에 쓸 사진을 영상에서 같은 시간 간격으로 뽑았습니다. 사람들은 정면에서 오래 멈추고 옆은 빨리 지나가서 정면 사진은 몰리고 옆모습은 비었습니다.
- 품질 검사는 전체 사진 중 등록된 비율만 봐서 한쪽 측면이 0장이어도 통과했습니다.

#### 해결
- 사진을 시간 간격이 아니라 각도 기준으로 뽑아 비어 있는 각도부터 채움
- 좌우 각도는 얼굴 인식 대신 휴대폰 자이로로 측정 (SfM이 계산한 각도와 1% 차이)
- 측면 누락 검사를 촬영 확인 · 프레임 추출 · 모델링 직전 세 곳에 두어 GPU 작업 전에 재촬영 안내

<details>
<summary>해결 과정 자세히 (6단계)</summary>
<br />

1. **원인 확인 실험**<br />
   영상에서 사진을 일부러 빼 각도 빈틈을 만들어 보니, 빈틈이 26°를 넘으면 측면이 빠지기 시작했습니다. 흐림과는 관계없었고 빈틈을 만든 18가지 경우 모두 기존 검사를 통과했습니다.
2. **정면에 멈춘 구간 잘라 내기**<br />
   정면 몰림은 줄었지만 멈추는 위치가 사람마다 달라 근본 해결로는 부족했습니다. 그래서 시간 기준을 버리기로 했습니다.
3. **사진을 각도 기준으로 뽑기** (채택)<br />
   각도를 칸으로 나누고 아직 사진이 없는 칸부터 채우자 등록률 91 → 98%, 측면 사진 125 → 210장이 됐습니다. 하지만 60°를 넘는 옆모습에서는 얼굴 인식이 각도를 놓쳐 같은 각도 사진이 겹쳤습니다.
4. **화면 변화가 적은 구간을 덜 뽑는 방법과 비교**<br />
   화면 변화는 조명과 손떨림에도 반응해서 한 기종은 좋아지고 다른 기종은 나빠졌습니다.
5. **좌우 각도는 휴대폰 자이로로 측정** (채택)<br />
   자이로 각도는 SfM이 계산한 각도와 거의 같았습니다(1% 차이). 등록 사진은 385 → 410장으로 늘고 빈틈은 12 → 6곳으로 줄었습니다. (자이로 축 방향 수정은 팀원 작업)
6. **검사를 앞 단계로 이동**<br />
   반대쪽 끝까지 돌지 않으면 촬영 확인 화면에서, 회전이 부족하면 프레임 추출에서, 한쪽 측면이 등록되지 않으면 모델링 전에 멈추고 재촬영을 안내합니다.

</details>

#### 결과
같은 웹 녹화 9건(6개 기종)을 두 방식으로 처리해 비교했습니다.
- 등록률 91 → 98%
- 측면 사진 녹화당 **14 → 23장** (9건 합계 125 → 210장)
- 8° 넘게 빈 각도 구간 47 → 23곳

---

### 03. 표정 트래킹에서 얼굴이 일그러지고 화면이 끊김

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/troubleshooting/ts3-tracking-dark.png" />
  <img src="assets/troubleshooting/ts3-tracking-light.png" width="100%" alt="표정 트래킹 일그러짐과 끊김의 원인과 결과" />
</picture>

#### 문제 상황
웹캠에 비친 표정을 내 3D 얼굴이 실시간으로 따라 하는 기능입니다. 고개를 돌리면 3D 얼굴이 일그러졌고, 눈 편집을 적용한 모델에서는 프레임당 58 ms가 걸려 화면이 끊겼습니다.

#### 원인
- 고개 방향을 잴 때 MediaPipe의 얼굴 윤곽 점까지 썼습니다. 윤곽 점은 얼굴의 정해진 자리가 아니라 화면에 보이는 테두리를 따라 미끄러지기 때문에, 고개를 돌리면 실제 피부 위치와 어긋납니다. 그래서 돌린 각도를 덜 쟀고, 모자란 회전이 표정으로 계산되어 얼굴이 일그러졌습니다.
- 눈 편집을 적용한 모델은 피부가 약 7만 정점으로 세분화되어 있는데, 매 프레임 이 7만 정점의 법선(음영을 정하는 표면 방향)을 다시 계산하고 있었습니다.

#### 해결
- 고개 방향은 눈 · 코 · 입처럼 자리가 고정된 점으로만 재고 윤곽 점은 제외
- 법선은 저장된 값에 표정이 만든 변화만 더함
- 7만 정점에서 바로 계산하지 않고 세분화 전 피부에서 계산한 뒤 옮김

<details>
<summary>해결 과정 자세히 (4단계)</summary>
<br />

1. **합성 시험으로 원인 확인**<br />
   고개를 20° 돌린 합성 입력으로 재 보니 6.6°로 나왔습니다. 윤곽 점이 테두리를 따라 미끄러지면서 돌린 각도를 깎아 먹고 있었습니다.
2. **윤곽 점을 고개 방향 계산에서 제외**<br />
   고개 방향은 자리가 고정된 점으로만 재고 표정을 푸는 계산에서도 윤곽 점을 뺐습니다.
3. **법선을 원래 값에 변화량만 더하기**<br />
   세분화 피부에서 법선을 매번 새로 구하면 움직임이 없어도 눈 밑이 애굣살처럼 도드라졌습니다(법선이 평균 6.6°, 최대 151° 틀어짐). 저장된 법선에 표정이 만든 변화만 더하도록 바꿨습니다.
4. **세분화 전 피부에서 계산하고 세분화 정점으로 옮기기**<br />
   7만 정점에서 직접 계산하지 않고, 세분화 전 피부에서 위치와 법선 변화를 구한 뒤 세분화 정점으로 옮겼습니다.

</details>

#### 결과
- 프레임당 처리 시간 **58 → 15.8 ms** (60fps 한 프레임 16.7 ms 안)
- 20° 돌린 고개를 6.6°로 재던 오차를 없애 고개를 돌려도 얼굴이 일그러지지 않음
- 웃을 때 눈 밑 법선 변화도 최대 11°로 줄어 음영이 자연스러워짐
- 지금 서비스의 표정 트래킹 기능에 적용

---

<details>
<summary><b>그 밖의 개선</b></summary>
<br />

| 문제 | 원인 | 해결 | 결과 |
|---|---|---|---|
| 일부 녹화에서 코가 한쪽으로 틀어짐 | 콧구멍을 비춘 사진들의 각도 차이가 작아 깊이가 불안정 | 깊이를 잴 수 없는 점은 쓰지 않음 | 콧기둥 위치 오차 −5.9 → −1.2 %IOD |
| 쌍꺼풀 선이 울퉁불퉁함 | 눈꺼풀 안쪽 면까지 함께 움직임 | 겉 피부만 표면 방향으로 움직임 | 안쪽까지 움직인 점 1,582~2,283개 → 0개 |
| 옆모습이 거북목처럼 쏠림 | 머리 기울기를 맞출 때 목까지 함께 돌아감 | 머리와 목의 기울기를 따로 추정 | 앞목 오차 −14.5 → −4.2 %IOD |

</details>

<sub>※ 수치는 개발 당시 같은 입력으로 잰 기록입니다.</sub>

<br />

## 🧰 기술

| 영역 | 기술 |
|---|---|
| AI · 3D | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![COLMAP](https://img.shields.io/badge/COLMAP-4B5563?style=flat-square) ![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=mediapipe&logoColor=white) ![GNM Head](https://img.shields.io/badge/GNM%20Head-4B5563?style=flat-square) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white) |
| Frontend | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Zustand](https://img.shields.io/badge/Zustand-4B5563?style=flat-square) |
| Backend | ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) |
| Infra | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square) ![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white) |

<img src="assets/architecture-ko.png" width="100%" alt="Preface 서비스 아키텍처" />

## 👥 팀

| 팀장 · FE · QA | INFRA · QA | BE · 발표 | AI · 3D · FE | AI · 3D | AI · 3D | AI · 챗봇 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [양은하](https://github.com/fnqleh3303-jpg) | [나주원](https://github.com/Juwon-Na) | [오민근](https://github.com/mingeunoh5312-svg) | [**고우정**](https://github.com/kwoooj) | [김채원](https://github.com/thiscw519) | [김민서](https://github.com/ssolunar) | [박민규](https://github.com/scnelmg) |
