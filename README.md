# 포트폴리오 (Streamlit)

이력과 경력, 데이터 프로젝트 4개를 메뉴로 넘겨 보는 **Streamlit 포트폴리오 앱**이다. 2025-02-04 ~ 2025-02-25에 만들었고 (커밋 기준), 내용도 그 시점에 맞춰져 있다.

**[포트폴리오 열기](https://lee-jin-woo-da-portfolio.streamlit.app/)** (오래 쓰지 않으면 앱이 잠든다. 화면의 `Yes, get this app back up!` 버튼을 누르면 다시 켜진다)

## 1. 화면 구성

왼쪽 메뉴에 화면 7개가 있고, 화면 하나가 파이썬 파일 하나다.

| 묶음 | 화면 | 내용 | 파일 |
|---|---|---|---|
| 자기소개 | 소개 | 이름, 연락처, 다루는 도구 (Python, MySQL, Tableau) | `project/intro.py` |
| 자기소개 | 이력사항 | 경력, 교육, 자격, 학력 | `project/resume.py` |
| 자기소개 | 경력사항 | 그로스 마케터로 일하며 상담 신청 과정을 줄인 사례. 개선 전후 화면과 그래프 | `project/luvd.py` |
| 프로젝트 | 대안 신용 평가 | 서울시민 통신 데이터로 신용카드 연체 여부 예측 | `project/alter_credit.py` |
| 프로젝트 | 실시간 뉴스 토픽 분석 | 네이버 뉴스 크롤링, 토픽 분석(LDA), 주식 차트 대시보드 | `project/news.py` |
| 프로젝트 | 나만의 수학 선생님 만들기 | Gemma 2 모델을 한국어 · 수학 데이터로 추가 학습하고 채팅 화면 제작 | `project/math_teacher.py` |
| 프로젝트 | 강아지 행복 지도 | 네이버 지도를 크롤링해 만든 Tableau 대시보드 | `project/happy_dog_map.py` |

**프로젝트별 원본 저장소**

| 프로젝트 | 기간 | 인원 | 맡은 일 | 저장소 |
|---|---|---|---|---|
| 대안 신용 평가 | 2024-12-27 ~ 2025-01-06 | 4명 | 기획, 모델링 | [Alternative-Credit-Scoring](https://github.com/ev1025/Alternative-Credit-Scoring) |
| 실시간 뉴스 토픽 분석 | 2025-01-13 ~ 2025-01-15 | 4명 | 기획과 업무 분담, 실시간 뉴스 크롤링과 해당 화면 제작 | [News_Crawling_Dashboard](https://github.com/ev1025/News_Crawling_Dashboard) |
| 나만의 수학 선생님 만들기 | 2024-09-15 ~ 2024-10-01 | 3명 | 기획과 업무 분담, 모델 파인튜닝과 화면 설계 전담 | [Gemma2_FineTuning_Math_Teacher_Mingle](https://github.com/ev1025/Gemma2_FineTuning_Math_Teacher_Mingle) |
| 강아지 행복 지도 | 2023-04-05 ~ 2023-04-14 | 1명 | 기획, 데이터 수집, 핵심 지표 설정, 대시보드 제작 | [happy_dog_map](https://github.com/ev1025/happy_dog_map) |

<br>

## 2. 구조

`main.py`가 화면 함수 7개를 페이지로 등록하고(`st.Page`) 왼쪽 메뉴를 만든다(`st.navigation`). 화면을 늘리려면 `project/`에 함수 하나를 만들고 `main.py`의 `page_dict`에 더하면 된다.

```
portfolio/
├─ main.py                    # 화면 등록, 왼쪽 메뉴, 공통 CSS
├─ project/
│  ├─ intro.py                # 소개
│  ├─ resume.py               # 이력사항
│  ├─ luvd.py                 # 경력사항 (Altair 그래프)
│  ├─ alter_credit.py         # 대안 신용 평가
│  ├─ news.py                 # 실시간 뉴스 토픽 분석
│  ├─ math_teacher.py         # 나만의 수학 선생님 만들기
│  ├─ happy_dog_map.py        # 강아지 행복 지도
│  └─ 프로젝트 샘플.py        # 새 화면을 만들 때 쓰는 탭 틀
├─ images/                    # 화면에 쓰는 그림 14장
├─ Fonts/                     # 한글 글꼴
├─ .devcontainer/             # GitHub Codespaces 설정
└─ requirements.txt
```

<br>

## 3. 실행 방법

```bash
git clone https://github.com/ev1025/portfolio.git
cd portfolio
pip install -r requirements.txt
pip install "streamlit>=1.36"   # requirements.txt 에 없다. 메뉴 기능(st.navigation)은 1.36부터 있다
streamlit run main.py
```

GitHub Codespaces로 열면 `.devcontainer/devcontainer.json`이 설치와 실행을 대신한다 (Python 3.11).
이 문서를 쓰면서 다시 실행해 보지는 않았다.

<br>

## 4. 알아 둘 점

- **화면 모양이 Streamlit 버전에 따라 달라질 수 있다**: 공통 CSS가 Streamlit이 자동으로 붙이는 클래스 이름(`.st-emotion-cache-...`) 5개를 쓰는데, 이 이름은 버전이 바뀌면 달라진다
- **경력사항의 마지막 성과 그래프는 실제 값이 아니다**: 실제 데이터의 크기를 조정한 값이고, 화면에도 그렇게 적혀 있다
- **설치 목록에 Streamlit이 빠져 있다**: `requirements.txt`에는 numpy와 matplotlib만 있어 위처럼 따로 설치한다
- **프로젝트 화면의 그림은 GitHub에 올린 이미지 주소를 쓴다**: 인터넷이 연결되어 있어야 보인다

<br>
