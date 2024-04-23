- 작성자: hmmini
- 작성일: 2023. 03. 21

**클래스의 속성 및 행위를 정의하고 클래스간의 의존관계를 나타냈습니다.**
**JoyMall의 [도메인 영역](https://github.com/f-lab-edu/joy-mall/wiki/%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%98%81%EC%97%AD)에 관한 글과 함께 봐주세요.**

## #7

<img width="1435" alt="image" src="https://github.com/f-lab-edu/joy-mall/assets/59166263/b96d7f0f-5db5-408b-87d9-9d4d3ff49451">

**수정된 사항**
- 의존관계 재수정

## #6
<img width="1675" alt="joy-mall-calss-diagram_6" src="https://github.com/f-lab-edu/joy-mall/assets/59166263/3d0cc227-4b86-4981-a63b-422292a6f562">

**수정된 사항**
- ProductOption 클래스 추가
- Product 클래스 속성 수정

<br><br>

## #5
<img width="1677" alt="joy-mall-calss-diagram_5" src="https://github.com/f-lab-edu/joy-mall/assets/59166263/bddb84a9-16ce-46c3-b971-7e89d3686c97">

**수정된 사항**
- ProductCategory 클래스 추가

<br><br>

## #4
<img width="1676" alt="joy-mall-calss-diagram_4" src="https://github.com/f-lab-edu/joy-mall/assets/59166263/4a036d4c-d949-4dad-bcf5-a9ee31f17c66">

**수정된 사항**
- Category 클래스 enum에서 일반 엔티티로 수정

<br><br>

## #3
<img width="1671" alt="joy-mall-class-diagram_3" src="https://github.com/f-lab-edu/joy-mall/assets/59166263/d2eb15b8-dc90-4843-806f-c33b92f1c595">

**수정된 사항**
- 도메인 영역별로 클래스 위치 조정
- 오탈자 수정

<br><br>


## #2
<img width="1677" alt="joy-mall-class-diagram_2" src="https://github.com/f-lab-edu/joy-mall/assets/59166263/ac4e230b-99c6-45eb-9de3-3566e08f92cf">

**수정된 사항**
- Customer, Seller 클래스의 일련 번호 customerId, sellerId를 추가해줬습니다.
  - 서비스가 확장성을 고려해 일련번호를 생성하였습니다.
  - 요구사항 변경에 따른 유연성을 유지하기 위해서 수정하였습니다.
- WishList 클래스에서 Customer와의 의존관계를 삭제하였습니다.
  - Use Case를 고려해봤을때 WishList 객체를 사용할때 Customer 클래스에 대한 모든 정보까지 알고 있을 필요가 없다고 생각했습니다. customerId를 객체가 생성될 때 스냅샷과 같이 저장해주어 결합도를 낮추었습니다.
- OrderItem 클래스에서 Product와의 의존관계를 삭제하였습니다.
  - 너무 많은 의존관계를 통해 #1에선 Payment 클래스가 Seller 클래스까지 조회할 수 있게 되어있습니다. 따라서 OrderItem 클래스가 Product의 모든 정보를 알고 있을 필요가 없다고 생각했습니다. 만약 필요하다면 orderItem의 productId를 통해 조회하는 방법 이용하는 것이 결합도를 낮춰주고 유연하다고 생각했습니다.
- Cart, CartItem 클래스 삭제
  - Cart, CartItem 객체는 인메모리 DB 또는 캐시를 이용하여 저장하는 방식으로 설계를 변경하였습니다.


<br><br>

## #1
<img width="1676" alt="joy-mall-class-diagram" src="https://github.com/f-lab-edu/joy-mall/assets/59166263/66e21f79-8227-4f2a-b06f-4b58b6038d80">
