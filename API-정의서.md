- 작성자: hmmini
- 작성일: 2024. 04. 03

## 목적

본 문서는 REST API를 효과적으로 이해하고 사용할 수 있도록 설계되었습니다.

REST API는 자원(resource)의 표현을 통해 그 자원에 대한 정보를 전달하며, HTTP 표준 메소드를 이용하여 자원의 처리를 요청합니다. 이를 통해 사용자는 웹 애플리케이션 또는 모바일 애플리케이션에서 필요한 데이터를 쉽고 효율적으로 접근할 수 있습니다.

<br>

## REST API 설계의 핵심 원칙
본 문서의 API는 아래의 원칙에 따라 작성되었습니다.

첫 번째 원칙은 자원(Resource)의 식별입니다. REST API는 URI를 통해 자원을 식별하며, 각 자원에 대한 행위는 HTTP 메소드(GET, POST, PUT, DELETE)로 표현됩니다.

두 번째 원칙은 상태 전달(Statelessness)입니다. REST API는 상태를 유지하지 않으며, 각 요청은 독립적으로 처리됩니다. 이는 서버의 확장성을 높이는 데 기여합니다.

세 번째 원칙은 캐시 가능(Cacheable)입니다. REST API 응답은 캐시될 수 있어야 하며, 이를 통해 네트워크 대역폭 사용을 줄이고 성능을 향상시킬 수 있습니다.

<br>

본 API 정의서는 프로젝트의 진행 상황에 따라 지속적으로 업데이트될 예정입니다.

## 구성 요소

### [1. Customer](https://github.com/f-lab-edu/joy-mall/wiki/Customer-API)

### [2. Seller](https://github.com/f-lab-edu/joy-mall/wiki/Seller-API)

### [3. Product](https://github.com/f-lab-edu/joy-mall/wiki/Product-API)

### [4. Category](https://github.com/f-lab-edu/joy-mall/wiki/Category-API)

### [5. ProductCategory](https://github.com/f-lab-edu/joy-mall/wiki/ProductCategory-API)

### [6. Order](https://github.com/f-lab-edu/joy-mall/wiki/Order-API)

### [7. OrderItem](https://github.com/f-lab-edu/joy-mall/wiki/OrderItem-API)

### [8. Payment](https://github.com/f-lab-edu/joy-mall/wiki/Payment-API)

### [9. Delivery](https://github.com/f-lab-edu/joy-mall/wiki/Delivery-API)

### [10. Address](https://github.com/f-lab-edu/joy-mall/wiki/Address-API)

### [11. Review](https://github.com/f-lab-edu/joy-mall/wiki/Review-API)

### [12. WishList](https://github.com/f-lab-edu/joy-mall/wiki/WishList-API)

