- 작성자: hmmini
- 작성일: 2024. 04. 03

## 4. Category

###  **4-1. 등록**

**POST** /categories

**Request Body**
| 속성   | 타입     | 설명      |
|------|--------|---------|
| name | string | 카테고리 이름 |

**Response Body**

**HTTP 201**
| 속성          | 타입     | 설명      |
|-------------|--------|---------|
| categoryId  | long   | 카테고리 id |
| name        | string | 카테고리 이름 |
| createdDate | string | 생성 시간   |
| updatedDate | string | 수정 시간   |

---

### **4-2. 목록 조회**

**GET** /categories

**Query Parameters**
| 속성        | 타입     | 설명     |
|-----------|--------|--------|
| name      | string | 이름     |
| page      | long   | 페이지 번호 |
| size      | long   | 조회 개수  |
| sort      | string | 정렬 속성  |
| direction | string | 정렬 방향  |

**Response Body**

**HTTP 200**
| 속성          | 타입     | 설명      |
|-------------|--------|---------|
| categoryId  | long   | 카테고리 id |
| name        | string | 카테고리 이름 |
| createdDate | string | 생성 시간   |
| updatedDate | string | 수정 시간   |

---

### **4-3. 조회**
**GET** /categories/{categoryId}

**Path Parameters**
| 속성         | 타입   | 설명      |
|------------|------|---------|
| categoryId | long | 카테고리 id |

**Response Body**

**HTTP 200**
| 속성          | 타입     | 설명      |
|-------------|--------|---------|
| categoryId  | long   | 카테고리 id |
| name        | string | 카테고리 이름 |
| createdDate | string | 생성 시간   |
| updatedDate | string | 수정 시간   |

---

### **4-4. 수정**
**PUT** /categories/{categoryId}

**Path Parameters**
| 속성         | 타입   | 설명      |
|------------|------|---------|
| categoryId | long | 카테고리 id |

**Request Body**
| 속성   | 타입     | 설명      |
|------|--------|---------|
| name | string | 카테고리 이름 |

**Response Body**

**HTTP 200**
| 속성          | 타입     | 설명      |
|-------------|--------|---------|
| categoryId  | long   | 카테고리 id |
| name        | string | 카테고리 이름 |
| createdDate | string | 생성 시간   |
| updatedDate | string | 수정 시간   |

---

### **4-5. 삭제**
**DELETE** /categories/{categoryId}

**Path Parameters**
| 속성         | 타입   | 설명      |
|------------|------|---------|
| categoryId | long | 카테고리 id |

**Response**

**HTTP  204**

---