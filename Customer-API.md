- 작성자: hmmini
- 작성일: 2024. 04. 03

## 1. Customer

### **1-1. 등록**

**POST** /customers

**Request Body**
| 속성          | 타입     | 설명     |
|-------------|--------|--------|
| email       | string | 이메일    |
| password    | string | 비밀번호   |
| name        | string | 이름     |
| phoneNumber | string | 휴대폰 번호 |

**Response Body**

**HTTP  201**
| 속성          | 타입     | 설명     |
|-------------|--------|--------|
| customerId  | long   | 고객 id  |
| email       | string | 이메일    |
| name        | string | 이름     |
| phoneNumber | string | 휴대폰 번호 |
| createdDate | string | 생성 시간  |
| updatedDate | string | 수정 시간  |

---

### **1-2. 로그인**

**POST** /customers/login

**Request Body**
| 속성       | 타입     | 설명   |
|----------|--------|------|
| email    | string | 이메일  |
| password | string | 비밀번호 |

**Response Body**

**HTTP  200**
| 속성         | 타입     | 설명    |
|------------|--------|-------|
| customerId | long   | 고객 id |
| email      | string | 이메일   |
| name       | string | 이름    |

---

### **1-3. 목록 조회**

**GET** /customers

**Query Parameters**
| 속성          | 타입     | 설명     |
|-------------|--------|--------|
| email       | string | 이메일    |
| name        | string | 이름     |
| phoneNumber | string | 휴대폰 번호 |
| page        | long   | 페이지 번호 |
| size        | long   | 조회 개수  |
| sort        | string | 정렬 속성  |
| direction   | string | 정렬 방향  |

**Response Body**

**HTTP 200**
| 속성       | 타입                | 설명    |
|----------|-------------------|-------|
| customer | array(**object**) | 고객 목록 |

customer: array(**object**)
| 속성          | 타입     | 설명     |
|-------------|--------|--------|
| customerId  | long   | 고객 id  |
| email       | string | 이메일    |
| name        | string | 이름     |
| phoneNumber | string | 휴대폰 번호 |
| createdDate | string | 생성 시간  |
| updatedDate | string | 수정 시간  |


---

### **1-4. 조회** 

**GET** /customers/{customerId}

**Path Parameters**
| 속성         | 타입   | 설명    |
|------------|------|-------|
| customerId | long | 고객 id |

**Response Body**

**HTTP 200**
| 속성          | 타입     | 설명     |
|-------------|--------|--------|
| customerId  | long   | 고객 id  |
| email       | string | 이메일    |
| name        | string | 이름     |
| phoneNumber | string | 휴대폰 번호 |
| createdDate | string | 생성 시간  |
| updatedDate | string | 수정 시간  |

---

### **1-3. 수정**

**PUT** /customers/{customerId}

**Path Parameters**
| 속성         | 타입   | 설명    |
|------------|------|-------|
| customerId | long | 고객 id |

**Request Body**
| 속성          | 타입     | 설명     |
|-------------|--------|--------|
| password    | string | 비밀번호   |
| name        | string | 이름     |
| phoneNumber | string | 휴대폰 번호 |

**Response Body**

**HTTP  200**
| 속성          | 타입     | 설명     |
|-------------|--------|--------|
| customerId  | long   | 고객 id  |
| email       | string | 이메일    |
| name        | string | 이름     |
| phoneNumber | string | 휴대폰 번호 |
| createdDate | string | 생성 시간  |
| updatedDate | string | 수정 시간  |

---

### **1-4. 삭제**

**DELETE** /customers/{customerId}

**Path Parameters**
| 속성         | 타입   | 설명    |
|------------|------|-------|
| customerId | long | 고객 id |

**Response**

**HTTP  204**

---