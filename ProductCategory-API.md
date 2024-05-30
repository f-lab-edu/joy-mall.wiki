- 작성자: hmmini
- 작성일: 2024. 04. 03

## 5. ProductCategory

###  **5-1. 등록**

**POST** /products/{productId}/categories/{categoryId}

**Path Parameters**
| 속성         | 타입   | 설명      |
|------------|------|---------|
| productId  | long | 상품 id   |
| categoryId | long | 카테고리 id |


**Response Body**

**HTTP 201**
| 속성                | 타입     | 설명         |
|-------------------|--------|------------|
| productCategoryId | long   | 상품 카테고리 id |
| productId         | long   | 상품 id      |
| categoryId        | long   | 카테고리 id    |
| createdDate       | string | 생성 시간      |
| updatedDate       | string | 수정 시간      |

---

### **5-2. 상품에 따른 카테고리 목록 조회**

**GET** /products/{productId}/categories

**Path Parameters**
| 속성        | 타입   | 설명    |
|-----------|------|-------|
| productId | long | 상품 id |

**Query Parameters**
| 속성        | 타입     | 설명     |
|-----------|--------|--------|
| page      | long   | 페이지 번호 |
| size      | long   | 조회 개수  |
| sort      | string | 정렬 속성  |
| direction | string | 정렬 방향  |

**Response Body**

**HTTP 200**
| 속성                | 타입     | 설명         |
|-------------------|--------|------------|
| productCategoryId | long   | 상품 카테고리 id |
| productId         | long   | 상품 id      |
| categoryId        | long   | 카테고리 id    |
| createdDate       | string | 생성 시간      |
| updatedDate       | string | 수정 시간      |

---

### **5-3. 카테고리에 따른 상품 목록 조회**
**GET** /categories/{categoryId}/products

**Path Parameters**
| 속성         | 타입   | 설명      |
|------------|------|---------|
| categoryId | long | 카테고리 id |

**Query Parameters**
| 속성        | 타입     | 설명     |
|-----------|--------|--------|
| page      | long   | 페이지 번호 |
| size      | long   | 조회 개수  |
| sort      | string | 정렬 속성  |
| direction | string | 정렬 방향  |

**Response Body**

**HTTP 200**
| 속성                | 타입     | 설명         |
|-------------------|--------|------------|
| productCategoryId | long   | 상품 카테고리 id |
| productId         | long   | 상품 id      |
| categoryId        | long   | 카테고리 id    |
| createdDate       | string | 생성 시간      |
| updatedDate       | string | 수정 시간      |

---

### **5-4. 특정 상품의 모든 카테고리 삭제**
**DELETE** /products/{productId}/categories

**Path Parameters**
| 속성        | 타입   | 설명    |
|-----------|------|-------|
| productId | long | 상품 id |

**Response**

**HTTP  204**

---

### **5-5. 특정 상품의 특정 카테고리 삭제**
**DELETE** /products/{productId}/categories/{categoryId}

**Path Parameters**
| 속성         | 타입   | 설명      |
|------------|------|---------|
| productId  | long | 상품 id   |
| categoryId | long | 카테고리 id |

**Response**

**HTTP  204**

---