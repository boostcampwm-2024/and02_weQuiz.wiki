### 📝 **회의 주제**

- 🌟 **주제 1**: DB 유형 수정
- 🌟 **주제 2**: AI
- 🌟 **주제 3**: 낱말 맞추기
- 🌟 **주제 4: 5주차 스프린트 작성**

---

### 💬 **주요 논의 내용**

1. **주제 1**: 퀴즈 결과 통계를 위해 DB 유형 수정

![image](https://github.com/user-attachments/assets/9b8b03a5-fca1-4138-9135-51c92da140a5)
    
    - DB mock data 구조 수정하기 ✅
    - 퀴즈 진행 참여자 / 관리자에서 해당 DB 구조 반영
        
        → question 생성 시 0 대신에 list(0,0,0,0) 넣기로 바꾸기
        
2. **주제 2**: AI
    - 클로버 스튜디오: HCX-003
        - 영민님 노션 링크 넣어주세요
    - 차트
        -  [참고 자료 1](https://github.com/jolenechong/androidWordCloud)
        -  [참고 자료 2](https://www.highcharts.com/)
        -  [참고 자료 3](https://velog.io/@danna-lee/iOS-%EC%95%B1-%ED%82%A4%EC%9B%8C%EB%93%9C-%EB%B2%84%EB%B8%94-%EC%B0%A8%ED%8A%B8-%EA%B0%9C%EB%B0%9C%EA%B8%B0-Swift%EB%A1%9C-%EB%B2%84%EB%B8%94-%EC%B0%A8%ED%8A%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)
3. **주제 3**: 낱말 맞추기 (우선 구현해보고 추가 결정해보자)
    - 유리
        
        
4. 주제 4: 5주차 스프린트 작성

---

## 스프린트 상세(백로그 및 이슈)

### 낱말 맞추기: epic(Question)

> 낱말 맞추기 DB 구조 설계(저녁 9시)
> 
- story(낱말 맞추기 문제를 출제할 수 있다)
    - 낱말 맞추기 UI 페어 프로그래밍
    - 낱말 맞추기: 문제 출제 화면 구현 - 유리
    - 낱말 맞추기: 문제 출제 기능 구현 - 유리
- story(낱말 맞추기 문제를 풀 수 있다.)
    - 낱말 맞추기: 퀴즈 진행 화면 UI 구현 - 훈님
    - 낱말 맞추기: 퀴즈 진행 기능 구현 - 훈님
- story(낱말 맞추기 문제 상세 정보를 확인할 수 있다.)
    - 낱말 맞추기 문제 상세 설명 UI 구현 - 시간 남는 사람이(유리 / 훈)
    - 낱말 맞추기: 문제 상세 설명 기능 구현 - 시간 남는 사람이(유리 / 훈)

### 3차 MVP 시작 전 세팅

- 결과 그래프(도넛) 스타일 취합하기
- 결과 분석(Word Cloud) 스타일 취합하기

![image](https://github.com/user-attachments/assets/787241df-daf2-4ddb-80be-8ff5e742eba5)

### 결과 그래프 (도넛)

- User choice 리스트 받아서 저장하기
- User choice 값을 기반으로 그래프 생성하기

### AI 문제 출제

- story(원하는 주제의 문제를 AI로 생성할 수 있다.)
    - retrofit 세팅 - 지훈
    - AI 문제 출제 UI 적용 (AI 문제 출제 버튼 + AI 문제 출제 다이얼로그) - 영민
    - clova studio api 연결 (json - > question) - 일영

### AI 결과 분석(카테고리별 취약점 분석)

- story(사용자의 취약점을 AI 결과 분석할 수 있다.)
    - 사용자 취약점 분석✅
    - 취약점을 Word Cloud로 UI 표현