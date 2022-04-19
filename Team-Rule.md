## ✅ General 

### Communication Guide
- 서로 의견 교환할 때 핵심 내용만 전달하기
- 명령조('-하세요','-해요') 와 같은 명령조 말 지양하고, '혹시', '괜찮을까요?', '어떨까요?' 와 같은 쿠션어 사용하여 상대방 배려하기
- 한 명이 의견 제시했을 때 모든 사람의 의견을 종합하여 결정하기
- 의견이 반반으로 갈릴 경우 중요도, 태스크 카드 일정을 고려하여 우선순위 정하기
 ( 너무 시간이 오래 걸릴경우 팀장이 의견 종합하여 결정하기 )
- 서로 감정이 상하거나 서운한 사항 있으면 담아두지 말고 바로바로 이야기 하기 
 

### Issue Sharing Guide

- 맡은 task에 대해 ```1시간``` 동안 고민, 구글링 해도 안되면 같은 Position 팀원에게 공유하기
- ```1시간``` 동안 같은 Position 팀원과 공유해서 안되면 팀원 전체에게 공유해 문제 해결하기


### Daily schedule

|시간|일정 내용|	세부|
|:--:|:--:|:--:|
|09:00	|standup	|전 날 추가 작업한 부분, 그 날 할 일 공유|
|09:30	|develop	|
|12:00	|lunch	|
|13:00	|meeting	|오전 이슈, 팔로업(선택 사항)|
|13:30	|develop	|
|17:00	|devlog	|PR 검토 후 merge, 각자 issue card 작성 |
|17:00	|code review|devlog 기반 공유|
|18:00|	dinner	|
|19:00	|develop|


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
Server [ADD] login auth 
```

#### Commit Message Rule
- <작업 영역> [Commit Type] <작업 내용> 순서로 작성하기
- 첫 글자와 커밋 타입은 대문자 사용하기
- <작업 영역>에는 Server 인지 Client 인지 적기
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

## code Style 

## prettier 규칙

```jsx
module.exports = {
  // 문자열은 홀따옴표(')로 formatting
  singleQuote: true,
  //코드 마지막에 세미콜른이 있게 formatting
  semi: true,
  //탭의 사용을 금하고 스페이스바 사용으로 대체하게 formatting
  useTabs: false,
  // 들여쓰기 너비는 2칸
  tabWidth: 2,
  // 객체나 배열을 작성 할 때, 원소 혹은 key-valueㅇ의 맨 뒤에 있는 것에도 쉼표를 붙임
  trailingComma: "all",
  // 코드 한줄이 maximum 80칸
  printWidth: 80,
  // 화살표 함수가 하나의 매개변수를 받을 때 괄호를 생략하게 formatting
  arrowParens: "avoid",
};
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


***


## PR 형식
코드 컨벤션을 잘 지켜주세요. 컨벤션 오류로 인한 불필요한 코멘트는 시간 낭비이기 때문에 지양하는 것이 좋습니다.

리뷰 가이드라인을 잘 작성해 주세요. 모든 코드 변경사항에는 의도가 필요합니다. 의도치 않게 변경된 부분이 있다면 되돌려 놓아야 하고, 줄바꿈과 같이 아주 단순한 변경사항이라도 그 부분을 리뷰어가 볼 필요가 없다면 “Just line change” 와 같은 코멘트를 달아 명시하여 리뷰 시간을 줄여줄 수 있을 것입니다. 또는 사용된 라이브러리 업데이트가 포함되었다면 해당 라이브러리의 릴리즈 노트 링크나 스크린샷을 첨부하는 것도 좋은 방법입니다.

작업중, 리뷰 가능 여부를 잘 명시해 주세요. 아직 코드를 작성 중일 때에는 [WiP] (Work in Progress) 를 타이틀 앞에 추가하고, 만약 작업이 끝났으면 이를 제거하고 review-needed 태그를 설정할 수 있습니다. 한 번 작업을 마쳤다고 끝난 것이 아니기 때문에 리뷰를 반영하는 중에도 이 과정을 반복하여 명시해 주세요.

## PR 제목

[Client] / edit: readme
## PR 본문

### PR 타입(하나 이상의 PR 타입을 선택해주세요)
- [ ] 기능 추가
- [ ] 기능 삭제
- [ ] 버그 수정
- [ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 반영 브랜치
ex) feat/login -> dev

### 변경 사항
ex) 로그인 시, 구글 소셜 로그인 기능을 추가했습니다.

### 테스트 결과
ex) 베이스 브랜치에 포함되기 위한 코드는 모두 정상적으로 동작해야 합니다. 결과물에 대한 스크린샷, GIF, 혹은 라이브 데모가 가능하도록 샘플API를 첨부할 수도 있습니다.


***


## Issue 형식
### Issue 제목
[title] / body
아래 형식을 복사해 Github Issue 의 템플릿으로 지정 후 해당 본문은 삭제하시면 됩니다.
### Issue 타입(하나 이상의 Issue 타입을 선택해주세요)
- [ ] 기능 추가
- [ ] 기능 삭제
- [ ] 버그 수정
- [ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 상세 내용
ex) Github 소셜 로그인 기능이 필요합니다.

### 예상 소요 시간
- [ ] `0.5h`
- [ ] `1h`
- [ ] `1.5h`
- [ ] `2h`
- [ ] `2.5h`
- [ ] `3h`

### 라벨
- 예상 소요 시간: `E: 1h`
- 그룹: `client`, `server`
- 긴급도: `High`, `Middle`, `Low`

### 변수 이름 - Camel-case
ex)clientLogin

### 파일 & 생성자 이름 - Pascal-case
ex) ClientSide

###node & npm 버전 통일
- Node v12.18.2
- NPM v6.14.5
