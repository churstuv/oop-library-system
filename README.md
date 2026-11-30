# 객체지향프로그래밍 팀 프로젝트 README

### 프로젝트 개요

프로젝트명 : 도서관 도서 대출·반납 관리 시스템

개발 목적 : 도서관 도서 대출·반납 관리 시스템을 만들면서 OOP를 실제 클래스 구조와 객체에 적용되도록 하는 연습을 위해 개발.

주요 기능 : 
1) 자료 등록 (도서, 잡지, 참고도서 분류)
2) 자료 검색 (1. 제목 저자로 검색, 2. 대소문자 무시, 3. 부분 일치 검색)
3) 회원 등록 (일반 회원, 학생 회원)
4) 대출 (회원의 도서 연체 여부, 대출 권수, 자료의 대출 여부 상태 검사)
5) 반납 (도서 연체 일수 계산하여 연체료 산출, 자료의 대출 여부 상태 복구)
6) 회원 대출 현황 및 이력 조회 
7) 연체 도서 목록 조회 (예상 연체료 포함하여 조회)
8) 날짜 설정 (시연 때 연체료 산출 등을 위한 기능)


### 팀 구성
팀원 : 2593033 이세준, 2593030 최현성

역할 분담 : 

이세준 (model 패키지, MemberPanel, OverduePanel, LoanTableModel, OverdueTableModel)


최현성 (service, exception, util/SampleDataFactory, MainFrame, BookPanel, AdminPanel, ItemTableModel, Dialogs, Main)


### 개발환경
java : JDK 21

intelliJ IDEA, Git, Github

라이브러리 :

java.time(일자, 일수 계산),

java.util, java.util.stream(자료와 회원 관리 및 검색),

javax.swing, java.awt(ui)

### 프로젝트 폴더 구조
src/com/library

|-- Main.java  : 객체 생성, 시연 데이터, 메인 창 띄우기

|-- model  : 도메인 객체 - 자료, 회원, 대출의 상태와 규칙이 있음. (자료, 회원, 대출 등과 같은 내용)

|-- service  : 업무 흐름 - 대출, 반납 등의 업무 흐름 담당. (오늘의 날짜 관리, 회원과 자료 등록 및 검색, 대출 반납 등의 업무 처리)

|-- exception  : 예외 상황 처리 (이미 대출 중인 책을 대출, 연체 중인 회원의 대출 시도 등 예외 상황에 대한 처리)

|-- util  : 시연용 데이터

|__ ui  : main 실행 시, 표시되는 창(ui)

### 실행 방법 설명
1) JDK, intelliJ IDEA 설치 및 저장소 내려받기(git clone https://github.com/churstuv/oop-library-system)
2) File → Project Structure → Project에서 Project SDK를 JDK 21로 설정합니다.
   src 폴더가 소스 루트로 인식되는지 확인. 아니라면 src를 우클릭해 Mark Directory as → Sources Root로 지정.
3) 빌드
4) main 실행

### OOP 적용 내용과 설계이유 설명

**은닉성** :

1) LibraryItem.status : 자료 상태(비치 중, 대출 중)는 `markOnLoan()`과 `markAvailable()`로만 바꿀 수 있게 함. 처음에는 status를 직접 바꿀 수 있었는데, 이미 대출 중인 책이 또 대출되는 실수가 생길 수 있어서 메소드 안에서 검사하도록 바꿈.
2) LibraryItem.id, title, author : `final`로 선언해 한 번 정하면 바꿀 수 없게 함. 자료 번호가 바뀌면 대출 기록과 맞지 않게 되기 때문임.
3) Member.activeLoans : 대출 목록을 `private`으로 감추고, 밖으로 넘길 때는 `Collections.unmodifiableList`로 감싸서 읽기만 가능하게 함. 대출 목록은 `addLoan()`, `removeLoan()`을 통해서만 바뀜.
4) Loan.returnDate : `markReturned()`로만 반납 처리하게 함. 이미 반납된 대출을 다시 반납하면 `IllegalStateException`이 발생함.
5) LibraryClock의 날짜 : `setToday()`에서 null이 들어오지 못하게 막음. 프로그램 전체의 날짜가 잘못된 값으로 바뀌는 것을 방지하기 위함.

**상속성** : 도서, 잡지, 참고도서는 모두 `LibraryItem`을 상속받음. 제목, 저자, 상태 관리 같은 공통 기능은 부모에 한 번만 작성하고, 대출 기간과 연체료처럼 종류마다 다른 값만 각 클래스에서 정함. 회원도 `Member`를 상속한 `GeneralMember`(최대 5권), `StudentMember`(최대 3권)로 나눔. 같은 코드를 복사해서 여러 번 쓰면 한 곳을 고칠 때 다른 곳도 고쳐야 하므로, 공통 부분을 부모로 올림.

**다형성** :

1) Magazine.calculateLateFee() : 잡지는 연체료가 1,000원을 넘지 않도록 상한이 있어서 부모의 `calculateLateFee()`를 override함. `Loan`은 자료가 잡지인지 확인하지 않고 `calculateFee()`만 호출하면 됨.
2) Member.getMaxLoanCount() : 일반 회원은 5권, 학생은 3권임. `canBorrowMore()`는 한 가지 코드로 두 회원 모두를 검사함.
3) Loan 생성자의 반납 예정일 계산 : `item.getLoanPeriodDays()`를 호출하면 책은 14일, 잡지는 7일 뒤로 자동 계산됨.
4) LoanService.borrow()의 `Loanable loanable = item;` : 실제 객체가 `Book`이든 `ReferenceBook`이든 `canBeLoaned()`를 호출하면 맞는 결과가 나옴.

**추상성** :

1) Loanable (인터페이스) : "대출 가능 여부"와 "대출 기간"을 알려 줘야 한다는 약속임. 대출 서비스는 이 약속만 믿고 자료를 확인하므로, 자료 종류가 늘어나도 서비스 코드는 고치지 않아도 됨.
2) LibraryItem, Member (추상 클래스) : `canBeLoaned()`, `getLateFeePerDay()`, `getMaxLoanCount()` 같은 메소드를 abstract로 선언함. 하위 클래스가 이 값을 정하지 않으면 컴파일 오류가 나도록 해서 빠뜨리는 실수를 막음.

**SOLID 원칙 관점에서 본 설계** :

- 단일 책임 원칙 : 자료 등록·검색은 `CatalogService`, 회원 등록은 `MemberService`, 대출과 반납의 순서는 `LoanService`가 맡음. 한 클래스가 여러 일을 하지 않도록 나눔.
- 개방-폐쇄 원칙 : 새 자료 종류(예: DVD)를 추가할 때 `LibraryItem`을 상속한 클래스만 새로 만들면 됨. `LoanService`와 `Loan`은 고치지 않음.
- 리스코프 치환 원칙 : `LoanService`는 `LibraryItem`으로 자료를 다루는데, 어떤 하위 클래스가 들어와도 같은 방식으로 동작함.
- 인터페이스 분리 원칙 : `Loanable`에는 메소드를 두 개만 넣음. 대출 서비스에 필요하지 않은 기능까지 강요하지 않으려고 함.
- 의존성 역전 원칙 : `LoanService`는 `CatalogService`, `MemberService`, `LibraryClock`을 생성자로 받음. 그래서 날짜를 바꿔서 시연하거나 테스트할 때 쉽게 교체할 수 있음.

**아쉬운 점과 개선 방향** :

1) 자료 종류를 구분하는 부분 : 화면의 `AdminPanel`과 `ItemTableModel`에서 종류를 `switch`나 `instanceof`로 나눔. 새 종류가 생기면 화면 코드도 고쳐야 함. 나중에는 `getTypeName()` 같은 메소드를 자료 클래스에 두고, 화면은 그 값을 그대로 보여주도록 바꾸면 좋을 것 같음.
2) 반납된 대출의 연체료 : `calculateFee()`가 반납일이 아니라 오늘 날짜를 기준으로 계산함. 반납이 끝난 대출은 반납일 기준으로 계산하도록 고쳐야 함.
3) `ReferenceBook`과 `Loanable` : 참고도서는 `Loanable`을 구현하지만 `canBeLoaned()`가 항상 `false`임. 대출 서비스가 먼저 이 값을 확인하므로 지금은 문제가 없지만, 설계를 더 나누면 더 깔끔해질 것 같음.


### 생성형 AI 활용
사용 도구 : Claude

활용 수준 : 이세준(1), 최현성(4)

주요 활용 내용 : 설계 검토, 클래스 구현, 오류 및 누락 사항 점검

AI 활용 위치:
- service 패키지 (LoanService, CatalogService, MemberService, LibraryClock)
- exception 패키지 (OverdueMemberException, LoanLimitExceededException, ItemNotAvailableException)
- util/SampleDataFactory (시연 데이터 생성)
- ui 패키지 (MainFrame, BookPanel, AdminPanel, ItemTableModel, Dialogs)
- Main (프로그램 시작점)
- model/Loan.java (dueDate 계산, isOverdue, getOverdueDays)
- model/Member.java (activeLoans 은닉, canBorrowMore, hasOverdue, removeLoan)
- model/Magazine.java (calculateLateFee 상한 처리)

### 기능 테스트 결과
시연 시나리오 1~9를 화면 없이 서비스 계층에서 실행해 확인했습니다. (JDK 21, 시연 데이터 적재 직후 기준)

| 시나리오 | 내용 | 결과 |
|---|---|---|
| 1 | '자바' 제목 검색 → B001 | 통과 |
| 2 | G001 B003 대출 → 반납 예정일 오늘+14일 | 통과 |
| 3 | G001 참고도서(R001) 대출 시도 → 대출 불가 예외 | 통과 |
| 4 | 연체 중인 S001 대출 시도 → 연체 차단 예외 | 통과 |
| 5 | 연체 목록에 M001 23일, 예상 연체료 1,000원(상한 적용) | 통과 |
| 6 | S001 M001 반납 → 연체료 1,000원, 이후 연체 해제 | 통과 |
| 7 | G001 현재 대출(B001) 및 이력(B002 반납 포함) 조회 | 통과 |
| 8 | 날짜를 14일 뒤로 설정 → B001 연체 목록 표시 | 통과 |
| 9 | 날짜를 오늘로 복구 | 통과 |

시나리오 8은 날짜를 15일 뒤로 설정해야 오늘 대출한 B003도 연체 목록에 나타납니다(반납 예정일 당일은 연체가 아님).

### 객체 지향 설계 개선 내용 (초기, 최종의 변경 사항과 변경 이유)

