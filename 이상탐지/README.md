# EWMA 및 환경 센서 기반 이상 징후 탐지 시스템

## 1. 프로젝트 설명

이 프로젝트는 전력 사용량(W) 및 기타 환경 센서(온도, 조도 등) 데이터를 분석하여 비정상적인 패턴이나 위험한 상황(과전류, 스파이크 등)을 탐지하는 시스템입니다.

최신 버전은 `v3` 모델(`home_env_power_detector_v3.py`)을 사용합니다.

## 2. 요구 사항

- Python 3.x
- `pandas`, `numpy` 라이브러리

라이브러리가 설치되어 있지 않다면, 터미널에서 아래 명령어를 실행하여 설치해 주세요.
```bash
pip install pandas numpy
```

## 3. 주요 파일 설명

- **`home_env_power_detector_v3.py`**: 핵심 탐지 로직이 들어있는 메인 v3 모델 파일입니다. (엔진)
- **`run_v3_test.py`**: v3 모델을 쉽게 실행하기 위한 스크립트입니다. (스위치)
- **`create_baseline.py`**: 새로운 데이터를 학습시켜 베이스라인 모델(.json)을 생성하는 스크립트입니다.
- **`ewma_baseline_ch01.json`**: 현재 학습된 베이스라인 모델 파일입니다.
- **`v3_anomalies_output.csv`**: 탐지된 이상 징후 이벤트가 저장되는 결과 파일입니다.

## 4. 사용 방법

### 4.1. 새로운 데이터 학습시키기 (베이스라인 생성)

새로운 '정상' 데이터를 학습시켜 자신만의 베이스라인 모델을 만들고 싶을 때 사용합니다.

1.  학습시킬 데이터(CSV 파일들)를 특정 디렉터리(예: `my_data` 폴더)에 넣습니다.
2.  `create_baseline.py` 파일을 열어 `INPUT_DIR` 변수를 데이터가 있는 디렉터리 경로(예: `my_data`)로 수정합니다.
3.  `OUTPUT_JSON` 변수에 생성될 베이스라인 파일의 이름을 지정합니다. (예: `my_baseline.json`)
4.  터미널에서 아래 명령어를 실행합니다.
    ```bash
    python create_baseline.py
    ```
5.  지정한 이름으로 새로운 베이스라인(.json) 파일이 생성됩니다.

### 4.2. 이상 징후 탐지 실행하기

학습된 베이스라인을 사용하여 새로운 데이터를 분석합니다.

1.  분석하고 싶은 데이터(CSV 파일)를 프로젝트 폴더에 넣습니다.
2.  `run_v3_test.py` 파일을 엽니다.
3.  아래 변수들을 자신의 환경에 맞게 수정합니다.
    - `INPUT_FILE`: 분석할 데이터 파일 이름으로 변경합니다. (예: `'my_new_data.csv'`)
    - `BASELINE_FILE`: 사용할 베이스라인 모델 파일 이름으로 변경합니다. (예: `'my_baseline.json'`)
    - `OUTPUT_FILE`: 결과가 저장될 파일 이름을 지정합니다.
4.  터미널에서 아래 명령어를 실행합니다.
    ```bash
    python run_v3_test.py
    ```
5.  탐지가 완료되면 지정한 `OUTPUT_FILE` 이름으로 결과 파일이 생성됩니다.

## 5. 결과 확인

탐지 결과는 `v3_anomalies_output.csv` (또는 `OUTPUT_FILE`로 지정한 파일)에 저장됩니다.

- **type**: 탐지된 이벤트의 종류 (`short_spike_suspect`, `overcurrent_near_limit` 등)
- **start**: 이벤트 시작 시간
- **end**: 이벤트 종료 시간
- **severity**: 심각도 (`warn` 또는 `alert`)
- **info_json**: 이벤트에 대한 상세 정보 (JSON 형식)
