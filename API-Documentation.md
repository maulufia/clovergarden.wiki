## BASE URI : http://clovergarden.co.kr/api/v1

**모든 Request는 contentType="application/x-www-form-urlencoded"입니다**  
**Version : v1**

***

### 로그인 API
[POST] /user/login

| 구분 | 파라미터 or 타입 | 설명 |
| :-- | :-- | --- |
| **@param** | id | 로그인 ID |
| **@param** | passwd | 패스워드 |
| **@return** | JSON  | 오류 시 JSON 텍스트, 승인 시 Array('success', token) 반환 |

### 회원가입
[POST] /user/signup

| 구분 | 파라미터 or 타입 | 설명 |
| :-- | :-- | --- |
| **@param** | id | 로그인 ID (이메일) |
| **@param** | passwd | 패스워드 |
| **@param** | phone | 핸드폰 번호 |
| **@return** | JSON  | 성공 메시지(join_success), 회원 id (database id) |

### 아이디 찾기
[POST] /user/findId

| 구분 | 파라미터 or 타입 | 설명 |
| :-- | :-- | --- |
| **@param** | user_name | 회원 이름 |
| **@param** | phone | 핸드폰 번호 |
| **@return** | JSON  | 아이디 |

### 비밀번호 찾기
[POST] /user/findPw

| 구분 | 파라미터 or 타입 | 설명 |
| :-- | :-- | --- |
| **@param** | user_id | 회원 아이디 |
| **@param** | user_name | 회원 이름 |
| **@param** | phone | 핸드폰 번호 |
| **@return** | JSON  | sendSms 리턴값 |

### 유저 정보를 불러옴 (로그인 한)
쓰지말것  
[GET] /user

| 구분 | 파라미터 or 타입 | 설명 |
| :-- | :-- | --- |
| **@param** | api_token  | USER TOKEN |
| **@return** | JSON  | user information |

### 내 정보 불러오기
[GET] /user/me

| 구분 | 파라미터 or 타입 | 설명 |
| :-- | :-- | --- |
| **@param** | api_token  | USER TOKEN |
| **@return** | JSON  | 유저 이름, 소속 기업, 썸네일(URL), 총 후원 금액 |

### 프로필 사진 업로드
[POST] /user/profile/upload

| 구분 | 파라미터 or 타입 | 설명 |
| :-- | :-- | --- |
| **@param** | api_token  | USER TOKEN |
| **@param** | upload_pic  | 업로드할 사진 (form data) |
| **@return** | JSON  | 유저 이름, 소속 기업, 썸네일(URL), 총 후원 금액 |

### 내 후원 내역 불러오기
[GET] /user/support

| 구분 | 파라미터 or 타입 | 설명 |
| :-- | :-- | --- |
| **@param** | api_token  | USER TOKEN |
| **@return** | JSON  | otype 후원 형태 |
| **@return** | JSON  | clover_seq 후원 기관 코드 (id 아님) |
| **@return** | JSON  | price 후원 금액 |
| **@return** | JSON  | 이하 생략 |

### 후원 기관 목록 불러옴
[GET] /company/list

| 구분 | 파라미터 or 타입 | 설명 |
| :-- | :-- | --- |
| **@return** | JSON  | seq 후원 기관 ID |
| **@return** | JSON  | code 후원 기관 변경 때 쓰이는 code |
| **@return** | JSON  | subject 후원 기관 명 |
| **@return** | JSON  | mobile_intro 후원 기관 소개 (모바일용) |
| **@return** | JSON  | mobile_thumbnail 후원 기관 리스트 썸네일 (모바일용) |
| **@return** | JSON  | mobile_image 후원 기관 이미지 (모바일용) |

### 후원 기관 세부 내역
[GET] /company/{company_id}

| 구분 | 파라미터 or 타입 | 설명 |
| :-- | :-- | --- |
| **@param** | company_id | 후원 기관 id |
| **@return** | JSON  | 후원 기관 불러오기의 리턴형식과 같음 |

### 공지사항 받아오기
[GET] /board/notice

| 구분 | 파라미터 or 타입 | 설명 |
| :-- | :-- | --- |
| **@return** | JSON  | 제목, 내용, 등록일 |

### 자주하는 질문 받아오기
[GET] /board/faq

| 구분 | 파라미터 or 타입 | 설명 |
| :-- | :-- | --- |
| **@return** | JSON  | 제목, 내용, 등록일 |

### 인증 번호 발송 API
** 실제 문자 발송되니 테스트는 적당히! **  
[GET] /sms/auth

| 구분 | 파라미터 or 타입 | 설명 |
| :-- | :-- | --- |
| **@param** | phone_num | 핸드폰 번호 |
| **@return** | JSON  | 인증번호 |