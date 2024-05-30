- 작성자: hmmini
- 작성일: 2024. 04. 03

## 8. Payment

###  **8-1. 등록**

**POST** /payments

**Request Body**
| 속성            | 타입     | 설명    |
|---------------|--------|-------|
| orderId       | long   | 주문 id |
| amount        | double | 결제 총합 |
| paymentMethod | string | 결제 수단 |
| paymentDate   | string | 결제 시간 |
| paymentStatus | string | 결제 상태 |

**Response Body**

**HTTP 201**
| 속성            | 타입     | 설명    |
|---------------|--------|-------|
| paymentId     | long   | 결제 id |
| amount        | double | 결제 총합 |
| paymentMethod | string | 결제 수단 |
| paymentDate   | string | 결제 시간 |
| paymentStatus | string | 결제 상태 |
| order         | object | 주문 정보 |

---

### **8-2. 목록 조회**

**GET** /payments

**Query Parameters**
| 속성            | 타입     | 설명     |
|---------------|--------|--------|
| amount        | double | 결제 총합  |
| paymentMethod | string | 결제 수단  |
| paymentDate   | string | 결제 시간  |
| paymentStatus | string | 결제 상태  |
| orderDate     | string | 주문 시간  |
| orderStatus   | string | 주문 정보  |
| page          | long   | 페이지 번호 |
| size          | long   | 조회 개수  |
| sort          | string | 정렬 속성  |
| direction     | string | 정렬 방향  |


**Response Body**

**HTTP 200**
| 속성            | 타입         | 설명    |
|---------------|------------|-------|
| paymentId     | long       | 결제 id |
| orderId       | long       | 주문 id |
| amount        | double     | 결제 총합 |
| paymentMethod | string     | 결제 수단 |
| paymentDate   | string     | 결제 시간 |
| paymentStatus | string     | 결제 상태 |
| order         | **object** | 주문 정보 |

order: **object**
| 속성          | 타입     | 설명    |
|-------------|--------|-------|
| orderId     | long   | 주문 id |
| orderDate   | string | 주문 시간 |
| status      | string | 주문 상태 |
| createdDate | string | 생성 시간 |
| updatedDate | string | 수정 시간 |

---

### **8-3. 조회**
**GET** /payments/{paymentId}

**Path Parameters**
| 속성        | 타입   | 설명    |
|-----------|------|-------|
| paymentId | long | 결제 id |

**Response Body**

**HTTP 200**
| 속성            | 타입     | 설명    |
|---------------|--------|-------|
| paymentId     | long   | 결제 id |
| orderId       | long   | 주문 id |
| amount        | double | 결제 총합 |
| paymentMethod | string | 결제 수단 |
| paymentDate   | string | 결제 시간 |
| paymentStatus | string | 결제 상태 |
| order         | object | 주문 정보 |

---

### **8-4. 수정**
**PUT** /payments/{paymentId}

**Path Parameters**
| 속성        | 타입   | 설명    |
|-----------|------|-------|
| paymentId | long | 결제 id |

**Request Body**
| 속성            | 타입     | 설명    |
|---------------|--------|-------|
| amount        | double | 결제 총합 |
| paymentMethod | string | 결제 수단 |
| paymentDate   | string | 결제 시간 |
| paymentStatus | string | 결제 상태 |

**Response Body**

**HTTP 200**
| 속성            | 타입     | 설명    |
|---------------|--------|-------|
| paymentId     | long   | 결제 id |
| orderId       | long   | 주문 id |
| amount        | double | 결제 총합 |
| paymentMethod | string | 결제 수단 |
| paymentDate   | string | 결제 시간 |
| paymentStatus | string | 결제 상태 |
| order         | object | 주문 정보 |

---

### **8-5. 삭제**
**DELETE** /payments/{paymentId}

**Path Parameters**
| 속성        | 타입   | 설명    |
|-----------|------|-------|
| paymentId | long | 결제 id |

**Response**

**HTTP  204**

---