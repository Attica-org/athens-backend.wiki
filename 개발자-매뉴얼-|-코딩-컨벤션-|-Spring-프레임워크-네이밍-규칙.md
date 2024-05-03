# Spring 프레임워크 네이밍 규칙

## 🚦 Controller 네이밍 규칙

> HTTP 요청 유형별 네이밍 규칙

### 🔍 GET 요청 (조회)

- `getAll<Resource>()`: 리소스 전체 목록 조회
- `get<Resource>By<Property>()`: 특정 속성을 기반으로 리소스 조회

### ✨ POST 요청 (생성)

- `post<Resource>()`: 새로운 리소스 추가

### 🔄 PUT 요청 (업데이트)

- `put<Resource>()`: 리소스 정보 업데이트

### 🗑️ DELETE 요청 (삭제)

- `delete<Resource>ById()`: 특정 리소스를 ID를 기반으로 삭제

#### 📌 예시

- `getAllUsers()`: 모든 사용자 목록 조회
- `postUser(UserDTO user)`: 새로운 사용자 추가

<br/>

## 💼 Service 네이밍 규칙

> 비즈니스 로직 반영 동사+명사 네이밍 규칙

### 🔍 조회

- `findAll<Resource>()`: 리소스 전체 목록 조회
- `find<Resource>By<Property>()`: 특정 속성을 기반으로 리소스 조회

### ✨ 생성

- `create<Resource>()`: 새로운 리소스 등록

### 🔄 업데이트

- `update<Resource>()`: 기존 리소스 정보 업데이트

### 🗑️ 삭제

- `delete<Resource>ById()`: 특정 리소스를 ID를 기반으로 삭제

#### 📌 예시

- `findAllUsers()`: 모든 사용자 목록 조회
- `createUser(UserDTO user)`: 새로운 사용자 등록


<br/>


## 📚 Repository 네이밍 규칙

> 데이터 영속성 계층의 JPA 네이밍 규칙

### 💾 기본 CRUD 작업

- `save()`: 새로운 리소스 저장 또는 기존 리소스 업데이트
- `findById()`: ID를 기반으로 리소스 조회
- `findAll()`: 모든 리소스의 목록 조회
- `deleteById()`: ID를 기반으로 리소스 삭제

### 🧩 커스텀 쿼리 메서드

- `findBy<Property>()`: 특정 속성을 기반으로 리소스 조회
- `countBy<Property>()`: 특정 속성을 만족하는 리소스 수 계산
- `existsBy<Property>()`: 특정 속성을 만족하는 리소스의 존재 여부 확인

#### 📌 예시

- `findByUsername(String username)`: 사용자 이름으로 사용자 조회
- `countByStatus(String status)`: 특정 상태를 가진 리소스 수 계산
- `existsByEmail(String email)`: 이메일을 가진 사용자의 존재 여부 확인