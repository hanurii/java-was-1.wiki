* 컴퓨터 사용은 50분 단위로 교체하기로 한다.
    * 작업한 것을 커밋한다. (master)
* 최소 각자 2번은 진행한다.
* 화 : 13시-17시
* 수 : 12시-14시
* 목 : 14시-16시
* 금 : 14시-17시
* daily scrum 
    * 끝나고 1시간 진행하기로 한다.

## Repository
* 하나의 repo를 공유한다.
    * https://github.com/Hamill210/java-was
### # Issue 
#### 회고
- 키워드와 함께 작성하고, 완성되면 Wiki 로 이동한다.
#### Label
- feature, Step1, Step2, 회고
#### 제목 : 내용
- 구현 기능 요약 : 체크박스가 포함된 상세 구현 기능
### # Branch 관리
|        | Local                                                        | Orgin                        | Upstream            |
| ------ | ------------------------------------------------------------ | ---------------------------- | ------------------- |
| URL    |                                                              | Hamill210/java-was           | code-squad/java-was |
| Branch | 개인, Step                                                   | 개인, Step                   | master              |
| Rule   | - 개인의 branch 에서 작업 <br />- 필요시 서로의 branch 를 pull | - 완성된 기능만 Step 에 push | Sqush 후 PR         |

  - 소스의 교환은 각자의 branch 에서 한다.

## 커밋 메세지 가이드
### # Header
#### Commit Type
* feat : 새로운 기능 추가
* refactor : 코드 리팩토링

#### Subject
변경된 내용 요약

### # Body
- 변경된 파일명 : 메소드명
  - 변경된 내용 상세

### # Footer
* associate with #이슈번호

```
Commit Type : Subject

Body

Footer
```
```aidl
feat : index page 구현

- index.java : returnIndex()
    - return 값으로 /resource/index.html 전달

associate with #1
```

## PR Guide 
> # Title 

### [Hamill&Dan][HTTP 웹서버 구현하기] Step1 Submit
 <br> <br>

> # Contents
## HTTP 웹서버 구현하기
### # Step 1 기능 구현 완료
- [x] Index 파일 읽기  
- [x] 회원가입 구현 
- [x] 로그인 구현 
- [x] 사용자 목록 페이지 구현 
- [x] Stylesheet 지원 구현 