**모든 Request는 contentType="application/x-www-form-urlencoded"입니다**
**Version : v1**

***

### 로그인 API
[POST] /user/login
* @param  $id 로그인 ID
* @param  $passwd 패스워드
* @return [JSON] 오류 시 JSON 텍스트, 승인 시 Array('success', token) 반환

### 회원가입
[POST] /user/signup
* @param  $id 회원  아이디 (이메일)
* @param  $name 회원 이름
* @param  $passwd 비밀번호
* @param  $phone 핸드폰 번호
* @return [JSON]  성공 메시지(join_success), 회원 id (database id)

### 아이디 찾기
[POST] /user/findId
* @param  $user_name 회원 이름
* @param  $phone 핸드폰 번호
* @return [JSON] 아이디

### 비밀번호 찾기
[POST] /user/findPw
* @param  $user_id 회원 아이디
* @param  $user_name 회원 이름
* @param  $phone 핸드폰 번호
* @return [JSON] sendSms 리턴값

### 유저 정보를 불러옴 (로그인 한)
쓰지말것
[GET] /user
* @return [JSON] user information

### 내 정보 불러오기
[GET] /user/me
* @return [JSON] 유저 이름, 소속 기업, 썸네일(URL), 총 후원 금액

### 내 후원 내역 불러오기
[GET] /user/support
* @return [JSON] otype 후원 형태
* @return [JSON] clover_seq 후원 기관 코드 (id 아님)
* @return [JSON] price 후원 금액
* @return [JSON] 이하 생략

### 후원 기관 목록 불러옴
[GET] /company/list
* @return seq 후원 기관 ID
* @return code 후원 기관 변경 때 쓰이는 code
* @return subject 후원 기관 명
* @return mobile_intro 후원 기관 소개 (모바일용)
* @return mobile_thumbnail 후원 기관 리스트 썸네일 (모바일용)
* @return mobile_image 후원 기관 이미지 (모바일용)

### 후원 기관 세부 내역
[GET] /company/{company_id}
* @param  [Integer] $company_id 후원 기관 id
* @return [JSON] getListOfCompany()의 return 형식과 같음

### 공지사항 받아오기
[GET] /board/notice
* @return [JSON] 제목, 내용, 등록일

### 자주하는 질문 받아오기
[GET] /board/faq
* @return [JSON] 제목, 내용, 등록일

### 인증 번호 발송 API
** 실제 문자 발송되니 테스트는 적당히! **
[GET] /sms/auth
* @param [Integer] phone_num 핸드폰 번호
* @return [JSON] 인증 번호
