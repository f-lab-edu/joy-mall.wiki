- 작성자: hmmini
- 작성일: 2024. 04. 03

## 9. Delivery

###  **9-1. 등록**

**POST** /deliveries

**Request Body**
| 속성             | 타입     | 설명    |
|----------------|--------|-------|
| orderId        | long   | 주문 id |
| deliveryStatus | string | 배송 상태 |

**Response Body**

**HTTP 201**
| 속성             | 타입     | 설명       |
|----------------|--------|----------|
| deliveryId     | long   | 배송 id    |
| deliveryStatus | string | 배송 상태    |
| trackingNumber | string | 운송장 번호   |
| shipmentDate   | string | 배송 출발 시간 |
| estimatedDate  | string | 배송 예정 시간 |
| arrivalDate    | string | 배송 도착 시간 |
| createdDate    | string | 생성 시간    |
| updatedDate    | string | 수정 시간    |
| order          | object | 주문 정보    |

---

### **9-2. 목록 조회**

**GET** /deliveries

**Query Parameters**
| 속성             | 타입     | 설명       |
|----------------|--------|----------|
| deliveryStatus | string | 배송 상태    |
| trackingNumber | string | 운송장 번호   |
| shipmentDate   | string | 배송 출발 시간 |
| estimatedDate  | string | 배송 예정 시간 |
| arrivalDate    | string | 배송 도착 시간 |
| orderDate      | string | 주문 시간    |
| orderStatus    | string | 주문 상태    |
| page           | long   | 페이지 번호   |
| size           | long   | 조회 개수    |
| sort           | string | 정렬 속성    |
| direction      | string | 정렬 방향    |

**Response Body**

**HTTP 200**
| 속성             | 타입         | 설명       |
|----------------|------------|----------|
| deliveryId     | long       | 배송 id    |
| deliveryStatus | string     | 배송 상태    |
| trackingNumber | string     | 운송장 번호   |
| shipmentDate   | string     | 배송 출발 시간 |
| estimatedDate  | string     | 배송 예정 시간 |
| arrivalDate    | string     | 배송 도착 시간 |
| createdDate    | string     | 생성 시간    |
| updatedDate    | string     | 수정 시간    |
| order          | **object** | 주문 정보    |

order: **object**
| 속성          | 타입     | 설명    |
|-------------|--------|-------|
| orderId     | long   | 주문 id |
| orderDate   | string | 주문 시간 |
| status      | string | 주문 상태 |
| createdDate | string | 생성 시간 |
| updatedDate | string | 수정 시간 |

---

### **9-3. 조회**
**GET** /deliveries/{deliveryId}

**Path Parameters**
| 속성         | 타입   | 설명    |
|------------|------|-------|
| deliveryId | long | 배송 id |

**Response Body**

**HTTP 200**
| 속성             | 타입     | 설명       |
|----------------|--------|----------|
| deliveryId     | long   | 배송 id    |
| deliveryStatus | string | 배송 상태    |
| trackingNumber | string | 운송장 번호   |
| shipmentDate   | string | 배송 출발 시간 |
| estimatedDate  | string | 배송 예정 시간 |
| arrivalDate    | string | 배송 도착 시간 |
| createdDate    | string | 생성 시간    |
| updatedDate    | string | 수정 시간    |
| order          | object | 주문 정보    |

---

### **9-4. 수정**
**PUT** /deliveries/{deliveryId}

**Path Parameters**
| 속성         | 타입   | 설명    |
|------------|------|-------|
| deliveryId | long | 배송 id |

**Request Body**
| 속성             | 타입     | 설명       |
|----------------|--------|----------|
| deliveryStatus | string | 배송 상태    |
| trackingNumber | string | 운송장 번호   |
| shipmentDate   | string | 배송 출발 시간 |
| estimatedDate  | string | 배송 예정 시간 |
| arrivalDate    | string | 배송 도착 시간 |

**Response Body**

**HTTP 200**
| 속성             | 타입     | 설명       |
|----------------|--------|----------|
| deliveryId     | long   | 배송 id    |
| deliveryStatus | string | 배송 상태    |
| trackingNumber | string | 운송장 번호   |
| shipmentDate   | string | 배송 출발 시간 |
| estimatedDate  | string | 배송 예정 시간 |
| arrivalDate    | string | 배송 도착 시간 |
| createdDate    | string | 생성 시간    |
| updatedDate    | string | 수정 시간    |
| order          | object | 주문 정보    |

---

### **9-5. 삭제**
**DELETE** /deliveries/{deliveryId}

**Path Parameters**
| 속성         | 타입   | 설명    |
|------------|------|-------|
| deliveryId | long | 배송 id |

**Response**

**HTTP  204**

---