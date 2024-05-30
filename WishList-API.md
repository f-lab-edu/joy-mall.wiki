- 작성자: hmmini
- 작성일: 2024. 04. 03

## 12. WishList

###  **12-1. 등록**

**POST** /wishLists

**Request Body**
| 속성         | 타입   | 설명    |
|------------|------|-------|
| customerId | long | 고객 id |
| productId  | long | 상품 id |

**Response Body**

**HTTP 201**
| 속성          | 타입     | 설명       |
|-------------|--------|----------|
| wishListId  | long   | 위시리스트 id |
| createdDate | string | 생성 시간    |
| updatedDate | string | 수정 시간    |
| customerId  | long   | 고객 id    |
| product     | object | 상품 정보    |

---

### **12-2. 목록 조회**

**GET** /wishLists

**Query Parameters**
| 속성                  | 타입     | 설명        |
|---------------------|--------|-----------|
| customerEmail       | string | 고객 이메일    |
| customerName        | string | 고객 이름     |
| customerPhoneNumber | string | 고객 휴대폰 번호 |
| productName         | string | 상품 이름     |
| page                | long   | 페이지 번호    |
| size                | long   | 조회 개수     |
| sort                | string | 정렬 속성     |
| direction           | string | 정렬 방향     |

**Response Body**

**HTTP 200**
| 속성          | 타입         | 설명       |
|-------------|------------|----------|
| wishListId  | long       | 위시리스트 id |
| createdDate | string     | 생성 시간    |
| updatedDate | string     | 수정 시간    |
| customerId  | long       | 고객 id    |
| product     | **object** | 상품 정보    |

product: **object**
| 속성            | 타입      | 설명      |
|---------------|---------|---------|
| productId     | long    | 상품 id   |
| name          | string  | 상품 이름   |
| description   | string  | 설명      |
| price         | double  | 가격      |
| stockQuantity | Integer | 재고      |
| imageUrl      | string  | 이미지 url |
| createdDate   | string  | 생성 시간   |
| updatedDate   | string  | 수정 시간   |

---

### **12-3. 조회**
**GET** /wishLists/{wishListId}

**Path Parameters**
| 속성         | 타입   | 설명       |
|------------|------|----------|
| wishListId | long | 위시리스트 id |

**Response Body**

**HTTP 200**
| 속성          | 타입     | 설명       |
|-------------|--------|----------|
| wishListId  | long   | 위시리스트 id |
| createdDate | string | 생성 시간    |
| updatedDate | string | 수정 시간    |
| customerId  | long   | 고객 id    |
| product     | object | 상품 정보    |

---

### **12-4. 삭제**
**DELETE** /wishLists/{wishListId}

**Path Parameters**
| 속성         | 타입   | 설명       |
|------------|------|----------|
| wishListId | long | 위시리스트 id |

**Response**

**HTTP  204**

---