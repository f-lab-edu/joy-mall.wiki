- 작성자: hmmini
- 작성일: 2023. 04. 22

## 서론
이 문서는 joyMall 이커머스 사이드 프로젝트의 DTO(Data Transfer Object) 네이밍 및 설계 규칙에 대해 설명합니다. Customer 엔티티를 예시로 사용하여 규칙을 설명합니다.

## DTO 네이밍 규칙

### 기본 규칙
- DTO 네이밍은 그 용도와 포함된 데이터를 명확하게 반영해야 합니다.
- 엔티티의 모든 필드를 DTO에 포함시키지 않습니다. 필요한 필드만 포함시킵니다.
- 필드 이름은 엔티티의 필드 이름과 동일하게 유지하도록 합니다.
- 패키지 구조는 `/dto/request`, `/dto/response` 로 분리합니다.

### 단순히 Customer 엔티티의 데이터를 전송하는 경우
- `Customer` 엔티티 예시:
  - **단순 데이터 요청**: `CustomerDTO`

### API 요청과 응답 분리
- API 요청과 응답에 따라 별도의 DTO를 정의합니다.
  - 요청 예: 고객 등록에는 `CustomerCreateRequest`
  - 응답 예: 고객 정보 조회에는 `CustomerDetailResponse`

### 다른 엔티티와 함께 반환해야 하는 경우
- `Customer` 와 `Review` 를 함께 반환해야 하는 경우
  - 응답 예: `CustomerWithReviewsResponse`
