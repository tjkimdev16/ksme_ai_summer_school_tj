# ksme_ai_summer_school_tj
대한기계학회 기계인공지능연구회 2026년 인공지능 여름학교 강의 및 실습 자료

7월 14일 전북대학교 김태진 교수 실습자료

## 구성

- [`0. KSME 2026 summer.ipynb`](<0. KSME 2026 summer.ipynb>) — 전체 실습자료 목차 (Colab에서 열어서 시작)
- [`1. PINN/`](<1. PINN/>) — PINN 실습자료 (2nd order ODE, Burgers, Inverse, Nondimension, Hard Constraint, Subdomain)
- [`2. DeepONet/`](<2. DeepONet/>) — DeepONet 실습자료 (Tutorial, Cantilever Beam, w/o Trunk network)
- [`3. FNO/`](<3. FNO/>) — FNO 실습자료
- [`4. GNO/`](<4. GNO/>) — GNO 실습자료 (Graph Neural Operator: 1. DeepONet과 동일 문제로 비교, 2. 2D 비정형 형상)

## 시작하기

### 1. Clone

```bash
git clone https://github.com/tjkimdev16/ksme_ai_summer_school_tj.git
cd ksme_ai_summer_school_tj
```

### 2. Python 환경 준비

Python 3.9 이상을 권장합니다. 가상환경(venv)을 새로 만들고 활성화하세요.

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

### 3. 패키지 설치

```bash
pip install -r requirements.txt
```

`requirements.txt`에는 실습에 필요한 `torch`, `numpy`, `scipy`, `matplotlib`, `gdown`, `jupyterlab`이 포함되어 있습니다.

> **GPU 사용 시:** 위 명령은 CPU용 PyTorch를 설치합니다. NVIDIA GPU + CUDA 환경에서 학습 속도를 높이려면 [PyTorch 공식 설치 가이드](https://pytorch.org/get-started/locally/)에서 자신의 CUDA 버전에 맞는 설치 명령으로 `torch`를 다시 설치하세요. 별도 GPU 환경이 없다면 각 노트북 상단의 Colab 배지를 눌러 구글 코랩(무료 T4 GPU)에서 실행하는 것을 권장합니다.

### 4. Jupyter 실행

```bash
jupyter lab
```

브라우저에서 열리면 `0. KSME 2026 summer.ipynb`부터 순서대로 실행하면 됩니다.

### 참고사항

- 일부 노트북(`1. PINN/3. PINN_inverse.ipynb`, `2. DeepONet/2. CB_DON.ipynb`, `2. DeepONet/3. CB_DON_with_mode.ipynb`, `2. DeepONet/1. DeepONet_tutorial.ipynb`, `4. GNO/1. GNO_tutorial.ipynb`)은 실행 중 `!wget` 명령으로 학습 데이터를 자동 다운로드합니다. 인터넷 연결이 필요하며, 로컬 Windows 환경에서 `wget`이 없다면 [Git for Windows](https://git-scm.com/download/win) 또는 `conda install wget` 등으로 설치해야 합니다.
- `3. FNO/1. FNO.ipynb`는 `!gdown` 명령으로 구글 드라이브에서 데이터를 받고, 코드 내부에서 `.cuda()`를 직접 호출하므로 **GPU 환경(또는 Colab GPU 런타임)이 필요**합니다.

## 문의처

* **담당 교수:** 전북대학교 김태진 교수
* **이메일:** tjkim@jbnu.ac.kr
