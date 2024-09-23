## 목차
1. [Users 테이블](#users-테이블)
2. [Products 테이블](#products-테이블)
3. [Product_Images 테이블](#product_images-테이블)
4. [Orders 및 Order_Options 테이블](#orders-및-order_options-테이블)
5. [Carts 테이블](#carts-테이블)
6. [Address 테이블](#address-테이블)
7. [Reviews 테이블](#reviews-테이블)

<br/>

---

<br/>


## Users 테이블
users 테이블은 사용자 정보를 저장하기 위한 테이블입니다. 

> 사용자별 이메일, 닉네임, 판매 여부 등을 저장하며, 이는 사이트에서 사용자 인증, 권한 부여 및 판매자와 구매자의 구분에 사용됩니다. <br/>
> 사용자의 고유 id를 기반으로 각 사용자의 정보를 참조할 수 있도록 하고, 다른 테이블들과 외래 키(FK) 관계를 맺어 데이터 일관성을 보장합니다.

```sql
Table users {
  id integer [pk, increment]
  email varchar [unique]
  isSeller boolean
  nickname varchar [unique] 
  created_at timestamp
  updated_at timestamp
}

```

<br/>

## Products 테이블
상품 정보를 저장하기 위한 테이블로, 상품의 이름, 설명, 가격, 재고, 원산지 등의 정보를 관리합니다.

> users 테이블과의 관계를 통해 상품을 등록한 사용자를 명확히 구분할 수 있습니다. 이는 판매자가 여러 상품을 관리하는 구조를 지원합니다.

```sql
Table products {
  id bigint [pk, increment] 
  name varchar
  description text [note: '제품 설명']
  price integer
  stock_quantity integer
  bean_type varchar [note: '원두 종류 (예: 아라비카, 로부스타)']
  origin varchar [note: '원산지 국가']
  weight varchar
  user_id integer
  created_at timestamp
  updated_at timestamp
}
```

<br/>

## Product_Images 테이블
상품의 이미지 URL을 저장하는 테이블입니다.

> 하나의 상품에 여러 개의 이미지를 추가할 수 있도록 product_id를 외래 키로 두고, 각 이미지의 URL을 저장해 상품 페이지에 다양한 이미지를 표시할 수 있게 설계했습니다

```sql
Table product_images {
  id integer [pk, increment]
  product_id bigint 
  image_url varchar
  created_at timestamp
}
```

<br/>

## Orders 및 Order_Options 테이블
orders 테이블은 사용자가 생성한 주문을 저장하며, 주문 상태, 총 금액, 결제 ID 등의 정보를 담습니다. <br/>
order_options 테이블은 주문 시 선택된 상품 옵션(수량, 로스팅, 분쇄 방식)을 추가로 관리합니다.

> 주문은 사용자의 id와 상품의 id를 참조하여 주문 생성 시점에서의 상태를 기록하고, 관련된 상품 옵션을 관리하기 위해 별도의 order_options 테이블을 두어 주문의 세부 사항을 관리할 수 있도록 했습니다.

```sql
Table orders {
  id integer [pk, increment]
  status varchar
  user_id integer
  address_id integer
  total_amount integer
  payment_id integer 
  created_at timestamp
}

Table order_options  {
  id integer [pk, increment]
  order_id integer
  quantity integer
  roasting varchar [note: '로스팅 정도 (Light, Medium, Dark)']
  grind varchar [note: '분쇄도 ( 굵게, 중간, 곱게)']
  product_id bigint
  created_at timestamp
}
```

<br/>

## Carts 테이블
carts 테이블은 사용자가 구매하려고 장바구니에 담은 상품을 임시로 저장하는 테이블입니다.

> 주문이 생성되기 전까지 사용자별 장바구니 상태를 저장하며, 이는 나중에 orders 테이블로 연결됩니다. <br/>
장바구니에 담긴 상품들은 products 테이블을 참조하여 해당 상품의 정보를 가져올 수 있도록 하였습니다.

```sql
Table carts {
  id integer [pk, increment]
  user_id integer [unique]
  product_id bigint
  created_at timestamp
}
```

<br/>

## Address 테이블
사용자의 배송지 정보를 관리하기 위한 테이블로, 여러 개의 주소를 저장할 수 있도록 user_id를 외래 키로 설정했습니다.

> 하나의 사용자가 여러 주소를 가질 수 있도록 설계했으며, 각 주소는 주문 시 배송지로 사용됩니다. 기본 주소를 표시할 수 있도록 is_default 필드를 추가했습니다.

```sql
Table address {
  id integer [pk, increment]
  postal_code varchar 
  street_address varchar  
  detail_address varchar 
  user_id integer
  is_default boolean
  request_message varchar 
  phone varchar
  name varchar
  created_at timestamp
}
```

<br/>

## Reviews 테이블
사용자가 구매한 상품에 대한 리뷰를 남길 수 있도록 한 테이블입니다. 향, 맛, 코멘트 등의 정보를 저장합니다.

> 리뷰는 사용자가 작성하므로 user_id와 관련 상품을 참조하는 product_id를 통해 사용자의 후기를 관리할 수 있게 설계했습니다.

```sql
Table reviews {
  id integer [pk, increment]
  aroma_rating integer [note: '향 평점 (0~5)']
  flavor_rating integer [note: '맛 평점 (0~5)']
  comment text 
  user_id integer
  product_id bigint
  order_id integer  
  created_at timestamp
  updated_at timestamp
}

```

<br/>

<br/>

