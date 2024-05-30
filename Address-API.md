- 작성자: hmmini
- 작성일: 2024. 04. 03

## 10. Address

###  **10-1. 등록**

**POST** /addresses

**Request Body**
| 속성                 | 타입     | 설명         |
|--------------------|--------|------------|
| customerId         | long   | 고객 id      |
| receiptName        | string | 수신인 이름     |
| receiptPhoneNumber | string | 수신인 휴대폰 번호 |
| region             | string | 지역         |
| city               | string | 시          |
| town               | string | 군          |
| street             | string | 구          |
| zipCode            | string | 우편 번호      |
| detail             | string | 상세 주소      |

**Response Body**

**HTTP 201**
| 속성                 | 타입     | 설명         |
|--------------------|--------|------------|
| addressId          | long   | 주소 id      |
| receiptName        | string | 수신인 이름     |
| receiptPhoneNumber | string | 수신인 휴대폰 번호 |
| region             | string | 지역         |
| city               | string | 시          |
| town               | string | 군          |
| street             | string | 구          |
| zipCode            | string | 우편 번호      |
| detail             | string | 상세 주소      |
| customer           | object | 고객 정보      |

---

### **10-2. 목록 조회**

**GET** /addresses

**Query Parameters**
| 속성                  | 타입     | 설명         |
|---------------------|--------|------------|
| receiptName         | string | 수신인 이름     |
| receiptPhoneNumber  | string | 수신인 휴대폰 번호 |
| region              | string | 지역         |
| city                | string | 시          |
| town                | string | 군          |
| street              | string | 구          |
| zipCode             | string | 우편 번호      |
| detail              | string | 상세 주소      |
| customerEmail       | string | 고객 이메일     |
| customerName        | string | 고객 이름      |
| customerPhoneNumber | string | 고객 휴대폰 번호  |

**Response Body**

**HTTP 200**
| 속성                 | 타입     | 설명         |
|--------------------|--------|------------|
| addressId          | long   | 주소 id      |
| receiptName        | string | 수신인 이름     |
| receiptPhoneNumber | string | 수신인 휴대폰 번호 |
| region             | string | 지역         |
| city               | string | 시          |
| town               | string | 군          |
| street             | string | 구          |
| zipCode            | string | 우편 번호      |
| detail             | string | 상세 주소      |
| customer           | object | 고객 정보      |

customer: **object**
| 속성          | 타입     | 설명     |
|-------------|--------|--------|
| customerId  | long   | 고객 id  |
| email       | string | 이메일    |
| name        | string | 이름     |
| phoneNumber | string | 휴대폰 번호 |
| createdDate | string | 생성 시간  |
| updatedDate | string | 수정 시간  |

---

### **10-3. 조회**
**GET** /addresses/{addressId}

**Path Parameters**
| 속성        | 타입   | 설명    |
|-----------|------|-------|
| addressId | long | 주소 id |

**Response Body**

**HTTP 200**
| 속성                 | 타입     | 설명         |
|--------------------|--------|------------|
| addressId          | long   | 주소 id      |
| receiptName        | string | 수신인 이름     |
| receiptPhoneNumber | string | 수신인 휴대폰 번호 |
| region             | string | 지역         |
| city               | string | 시          |
| town               | string | 군          |
| street             | string | 구          |
| zipCode            | string | 우편 번호      |
| detail             | string | 상세 주소      |
| customer           | object | 고객 정보      |

---

### **10-4. 수정**
**PUT** /addresses/{addressId}

**Path Parameters**
| 속성        | 타입   | 설명    |
|-----------|------|-------|
| addressId | long | 주소 id |

**Request Body**
| 속성                 | 타입     | 설명         |
|--------------------|--------|------------|
| receiptName        | string | 수신인 이름     |
| receiptPhoneNumber | string | 수신인 휴대폰 번호 |
| region             | string | 지역         |
| city               | string | 시          |
| town               | string | 군          |
| street             | string | 구          |
| zipCode            | string | 우편 번호      |
| detail             | string | 상세 주소      |

**Response Body**

**HTTP 200**
| 속성                 | 타입     | 설명         |
|--------------------|--------|------------|
| addressId          | long   | 주소 id      |
| receiptName        | string | 수신인 이름     |
| receiptPhoneNumber | string | 수신인 휴대폰 번호 |
| region             | string | 지역         |
| city               | string | 시          |
| town               | string | 군          |
| street             | string | 구          |
| zipCode            | string | 우편 번호      |
| detail             | string | 상세 주소      |
| customer           | object | 고객 정보      |

---

### **10-5. 삭제**
**DELETE** /addresses/{addressId}

**Path Parameters**
| 속성        | 타입   | 설명    |
|-----------|------|-------|
| addressId | long | 주소 id |

**Response**

**HTTP  204**

---