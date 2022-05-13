## ✅ General 

### Communication Guide
- 서로 의견 교환할 때 핵심 내용만 전달하기
- 명령조('-하세요','-해요') 와 같은 명령조 말 지양하고, '혹시', '괜찮을까요?', '어떨까요?' 와 같은 쿠션어 사용하여 상대방 배려하기
- 한 명이 의견 제시했을 때 모든 사람의 의견을 종합하여 결정하기
- 의견이 반반으로 갈릴 경우 중요도, 태스크 카드 일정을 고려하여 우선순위 정하기
 ( 너무 시간이 오래 걸릴경우 팀장이 의견 종합하여 결정하기 )
- 서로 감정이 상하거나 서운한 사항 있으면 담아두지 말고 바로바로 이야기 하기 

### To do
- 건강 문제 등으로 부득이한 상황이 발생했을 시 팀원에게 사전에 알리고 양해를 구합니다.
- 맡은 task에 대해 ```3시간``` 동안 고민, 구글링 해도 안되면 팀원 전체에게 문제를 공유해 해결방법을 찾아봅니다.
- 자신이 맡은 임무는 책임감있게 수행합니다.
- 팀원간 이견이 있을 시 다수결에 의해 선택합니다.
- 맡은 기능에 대해 팀 차원에서 확장성 있게 시너지를 낼 수 있도록 노력합니다.

🙏🏻 하루 30분 이상 걷기 등의 가벼운 운동을 통해 건강 유지하기 !

### Not To do
- 팀원들과 상의 없이 push 및 merge 하는 행위
- 시간 약속에 늦거나, 사전 알림 없이 미팅에 불참하는 행동
- 정해진 commit 메세지를 지키지 않는 행위

### Daily schedule
- 주중 & 토요일
> 09:00 : 미팅 - 서로 해야 할 일을 체크하고 팀원과 현재 진행 상황에 대해 리뷰합니다

> 12:00 ~ 13:00 : 점심 식사 

> 18:00 ~ 19:30 : 저녁 식사 및 휴식 

> 22:00 : 미팅 - 코드 리뷰 및 완성된 기능이 있을 시 코드 머지 작업

- 일요일
> 13:00 : 미팅 - 현재까지 작업한 것을 리뷰하고, 오늘 해야할 일을 서로 체크합니다.

> 18:00 ~ 19:00 : 저녁 식사

> 22:00 : 미팅 - 코드 리뷰 및 완성된 기능이 있을 시 코드 머지 작업


## ✅ Git

### Git Rule
- .gitignore에 node_modules, .env, package-lock.json 기재하기
- feature에서 분기되는 브랜치의 경우 feature/<기능|컴포넌트> 형식으로 작성하기
- dev브랜치에서 feature브랜치 생성 후 feature 브랜치에서 작업하기
- Pull Request만으로 dev 브랜치에 merge 하기 (dev와 master 브랜치에 직접 푸시하지 않기)
- merge 후, 로컬과 원격에 있는 feature 브랜치 삭제하기
- 개인 작업할 경우 다음날 09:00 전까지 dev 브랜치로 PR 보내기


### Git Workflow

#### Leader
1. 초기 레포지토리를 받아 local에 클론하기
2. master 브랜치에서 초기 세팅하기
3. 그대로 dev 브랜치 생성하기
4. 초기 레포지토리의 dev에 푸시 후 master 브랜치에 merge하기

#### Member
1. fork 후 로컬에 clone하기
2. dev 브랜치를 기반으로 feature 브랜치 생성하기
3. feature 브랜치에서 완성되면 해당 브랜치로 푸시하기
4. P/R을 upstream dev 브랜치로 요청하기
5. (업데이트가 있을 때) upstream으로부터 pull하여 최신화된 정보 동기화하기



### Commit

#### 올바른 커밋 메세지 작성 예
```js
[ADD] login auth 
```

#### Commit Message Rule
- [Commit Type] <작업 내용> 순서로 작성하기
- 첫 글자와 커밋 타입은 대문자 사용하기
- Commit Type 제외한 나머지 부분은 명사 사용하기(동명사, 관사 사용하지 말기)
- 줄 바꿈을 통해서 제목과 본문을 구분하기

#### Commit Type 

|Type	|Description	|
|:--:|:--:|
|FIX	|올바르지 않은 동작을 수정	|
|ADD	|코드나 테스트, 예제, 문서 등의 추가	|
|REMOVE	|코드의 삭제|	
|USE	|특별히 무언가를 사용해 구현	|
|REFACTOR	|코드 리팩터링	|	
|IMPROVE	|호환성, 테스트 커버리지, 성능, 검증 기능, 접근성 등 향상	|
|REVISE	|문서의 개정	|
|RENAME	|폴더, 파일, 함수, 변수 이름 변경||	

## ✅ Stack Version

- npm (8.1.0)

- node (16.13.0)

- Front-end
    - React (18.0.0)
    - react-dom (18.0.0)
    - react-router-dom (6.3.0)
    - styled-components (5.3.5)
    - axios (0.26.1)
    - browser-image-compression (2.0.0)
    - dotenv (16.0.0)
    - intersection-observer (0.12.0)
    - react-google-login (5.2.2)
    - react-icons (4.3.1)
    - react-loading (2.0.3)
    - react-scripts (5.0.1)
    - start (5.1.0)
    - styled-reset (4.3.4)
    - web-vitals (2.1.4)

- Back-end
    - aws-sdk (2.1119.0)
    - axios (0.26.1)
    - bcrypt (5.0.1)
    - cookie-parser (1.4.6)
    - cors (2.8.5)
    - dotenv (16.0.0)
    - express (4.17.3)
    - google-auth-library (8.0.2)
    - helmet (5.0.2)
    - jsonwebtoken (8.5.1)
    - morgan (1.10.0)
    - multer (1.4.4)
    - multer-s3 (2.10.0)
    - mysql2 (2.3.3)
    - pm2 (5.2.0)
    - sequelize (6.19.0)
    - sequelize-cli (6.4.1)

---
## ✅ Code Style

### Prettier format
```js
{
  // 들여쓰기 너비는 2칸
  "tabWidth": 2,
  // 화살표 함수가 하나의 매개변수를 받을 때 괄호를 생략하게 formatting
  "arrowParens": "avoid",
  // 문자열은 홀따옴표(')로 formatting
  "singleQuote": true,
  //코드 마지막에 세미콜른이 있게 formatting
  "semi": true,
  // 객체나 배열을 작성 할 때, 원소 혹은 key-value의 맨 뒤에 있는 것에도 쉼표를 붙임
  "trailingComma": "all",
   // 코드 한줄이 maximum 80칸
  "printWidth": 80
}
```
## eslint 규칙

```jsx
 npm i eslint -D
 npm i eslint-plugin-import -D
 npm i eslint-plugin-react -D
 npm i eslint-plugin-react-hooks -D
```

```
{
  //기본 포멧팅 설정
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
  //자동포멧팅
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true,
  },
  "editor.formatOnSave": false,
}
```