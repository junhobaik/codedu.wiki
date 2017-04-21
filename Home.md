# `<Code>du` Team

### Common Rule
- 자신의 진행상황(Todo, Doing, Done)을 현황판에 항시 반영합니다.
- 결석, 오후 출석과 같은 경우 하루 전 Slack을 통해서 미리 알립니다.

---

### Scrum

- 수업일정에 맞춰 하루 스크럼 일정을 조정합니다.
- 하루에 한번은 꼭 스크럼을 합니다.
- 스크럼은 간단한 대화로 이루어집니다.
- 스크럼 후에 자신의 내용을 간단하게 [스크럼 기록][1]에 남깁니다.
- 금요일 데모 후에는 이번주의 진행 상황을 확인하고 다음 주 목표를 계획하는 시간을 가집니다.

---

### Issue
**\[페이지\]설명**
- `[회원정보수정]현재 페이지 표시` 와 같은 예로 제목 표기
- 설명/완료조건(체크리스트 형식) 으로 본문 기술
- issue close시 완료조건에 구현에 대한 간단한 설명과 해당 commit id를 넣어 comment 작성

---

### Commit

**`[동작]제목`**

- 동작은 ADD, UPDATE, FIX와 같은 동작을 영문 대문자로 대괄호 안에 기록합니다.
- 제목은 Commit 내용을 알기 쉽게 명확하게 한글 또는 영문으로 기록합니다.
- 본문은 불필요시 생략가능하나 적는 것을 권장합니다.

```
예) [ADD] Header View 레이아웃 구현
```

---

### Branch

- Matser 는 배포 릴리즈 버전마다 갱신됩니다.
- master 하위 dev 브랜치를 개발 브랜치로 둡니다.
- dev 브랜치 아래 자신의 이니셜을 이용 브랜치 생성하여 작업합니다.
  - ex) `BJH_HeaderButtonFunction`
  - 필요시 자신의 이니셜 브랜치를 두고 그 하위에서 작업, 
    다시 자신의 이니셜 브랜치로 merge, 
    그 이니셜 브랜치를 dev로 merge하는 과정도 가능합니다.
  - ex) `BHJ` > `BJH_HeaderButton` , `BJH_ContentView`

---

### Pull requests

- commit naming, 기본 설정된 문장 사용
`Merge pull request #72 from junhobaik/BJH-login`

---

### Convention

- HTML / CSS
  - class : 구역-요소-설명 `header-input-name`
  - id : id작성시 구분은 _ 를 사용합니다.
- JavaScript
  - 변수명 : `isActive`, `strName`, `numCount` 와 같이 타입을 알 수 있도록 작성
  - 함수명 : `addUser`, `editName` 와 같이 동작을 알 수 있도록 작성
  - 괄호 : `{ }` 생략 없이 항상 사용을 권장
  - 함수 사이사이 또는 문맥에 따라 빈줄을 적절히 사용하여줍니다.
  - 코드 끝에는 빈줄을 추가합니다

[1]:https://github.com/junhobaik/codedu/wiki/Daily-Scrum

---

### Tech Stack

- FrontEnd
  - HTML5 / CSS3
  - JavaScript
  - React (create-react-app)

- BackEnd
  - Node.js (express)
  - MongoDB
  - MySQL

- DevOps
  - webpack
  - 배포(미정)

- Utilities
  - Github
  - Google Docs
  - Slack