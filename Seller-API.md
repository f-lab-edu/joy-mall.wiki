- 작성자: hmmini
- 작성일: 2024. 04. 03

## 2. Seller

### **2-1. 등록**

**POST** /sellers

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
| sellerId    | long   | 판매자 id |
| email       | string | 이메일    |
| name        | string | 이름     |
| phoneNumber | string | 휴대폰 번호 |
| createdDate | string | 생성 시간  |
| updatedDate | string | 수정 시간  |

---

### **2-2. 로그인**

**POST** /sellers/login

**Request Body**
| 속성       | 타입     | 설명   |
|----------|--------|------|
| email    | string | 이메일  |
| password | string | 비밀번호 |

**Response Body**

**HTTP  200**
| 속성       | 타입     | 설명     |
|----------|--------|--------|
| sellerId | long   | 판매자 id |
| email    | string | 이메일    |
| name     | string | 이름     |

---

### **2-3. 목록 조회**

**GET** /sellers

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
| 속성      | 타입                | 설명     |
|---------|-------------------|--------|
| sellers | array(**object**) | 판매자 목록 |

sellers: array(**object**)
| 속성          | 타입     | 설명     |
|-------------|--------|--------|
| sellerId    | long   | 판매자 id |
| email       | string | 이메일    |
| name        | string | 이름     |
| phoneNumber | string | 휴대폰 번호 |
| createdDate | string | 생성 시간  |
| updatedDate | string | 수정 시간  |

---

### **2-4. 조회** 

**GET** /sellers/{sellerId}

**Path Parameters**
| 속성       | 타입   | 설명     |
|----------|------|--------|
| sellerId | long | 판매자 id |

**Response Body**

**HTTP 200**

| 속성          | 타입     | 설명     |
|-------------|--------|--------|
| sellerId    | long   | 판매자 id |
| email       | string | 이메일    |
| name        | string | 이름     |
| phoneNumber | string | 휴대폰 번호 |
| createdDate | string | 생성 시간  |
| updatedDate | string | 수정 시간  |

---

### **2-3. 수정**

**PUT** /sellers/{sellerId}

**Path Parameters**
| 속성       | 타입   | 설명     |
|----------|------|--------|
| sellerId | long | 판매자 id |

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
| sellerId    | long   | 판매자 id |
| email       | string | 이메일    |
| name        | string | 이름     |
| phoneNumber | string | 휴대폰 번호 |
| createdDate | string | 생성 시간  |
| updatedDate | string | 수정 시간  |

---

### **2-4. 삭제**

**DELETE** /sellers/{sellerId}

**Path Parameters**
| 속성       | 타입   | 설명     |
|----------|------|--------|
| sellerId | long | 판매자 id |

**Response**

**HTTP  204**

---