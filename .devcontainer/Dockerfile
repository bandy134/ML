FROM python:3.11

# 작업 디렉토리
WORKDIR /workspace

# 기본 유틸 설치
RUN apt-get update && apt-get install -y \
    build-essential \
    git \
    curl \
    && rm -rf /var/lib/apt/lists/*

# pip 최신화
RUN pip install --upgrade pip setuptools wheel

# 자주 쓰는 분석 패키지
RUN pip install \
    numpy pandas scipy seaborn matplotlib \
    scikit-learn \
    statsmodels pingouin \
    jupyterlab ipykernel \
    biopython \
    scikit-bio \
    xgboost shap

CMD [ "bash" ]
