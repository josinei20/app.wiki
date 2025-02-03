name: Build iOS App

on:
  push:
    branches:
      - main  # ou qualquer outro branch que você deseja

jobs:
  build:
    runs-on: macos-latest  # Usando o macOS disponível no GitHub Actions

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up Python
      uses: actions/setup-python@v2
      with:
        python-version: '3.x'

    - name: Install dependencies
      run: |
