# 이마트 상품 크롤링 프로젝트

## 프로젝트 개요

이 프로젝트는 Python을 사용하여 [이마트몰](https://emart.ssg.com/)의 상품명을 크롤링하는 스크립트입니다. `Selenium` 라이브러리를 사용하여 웹 브라우저를 자동화하고, 상품명을 수집하여 `pandas`를 통해 Excel 파일로 저장합니다.

## 주요 기능

-   Selenium을 이용한 웹 페이지 자동화 및 데이터 스크래핑
-   이마트몰의 특정 카테고리 상품명 수집
-   수집된 데이터를 Excel 파일(`result1.xlsx`)로 저장

## 요구 사항

-   Python 3.x
-   `selenium`
-   `pandas`
-   `openpyxl` (pandas에서 Excel 파일을 다루기 위해 필요)
-   Chrome 웹 브라우저
-   ChromeDriver

## 설치

1.  **필요한 라이브러리 설치**

    ```bash
    pip install selenium pandas openpyxl
    ```

2.  **ChromeDriver**

    이 프로젝트는 `chromedriver.exe`를 포함하고 있습니다. 사용 중인 Chrome 브라우저 버전과 호환되는지 확인하세요. 만약 버전이 맞지 않는다면, [ChromeDriver 다운로드 페이지](https://chromedriver.chromium.org/downloads)에서 버전에 맞는 드라이버를 다운로드하여 프로젝트 폴더에 교체해야 합니다.

## 사용법

1.  Jupyter Notebook 또는 Python 환경에서 `day01.ipynb` 파일을 엽니다.
2.  노트북의 셀을 순서대로 실행합니다.
3.  실행이 완료되면, 프로젝트 폴더에 `result1.xlsx` 파일이 생성됩니다. 이 파일에는 크롤링된 상품명이 포함되어 있습니다.

## 프로젝트 구조

```
/
├── chromedriver.exe
├── day01.ipynb
├── LICENSE.chromedriver
├── readme.md
├── result1.xlsx
└── THIRD_PARTY_NOTICES.chromedriver
```

-   `day01.ipynb`: 메인 크롤링 코드가 포함된 Jupyter Notebook 파일
-   `chromedriver.exe`: Chrome 브라우저 자동화를 위한 드라이버
-   `result1.xlsx`: 크롤링 결과가 저장되는 Excel 파일
-   `readme.md`: 프로젝트 설명 파일