# Main
## GET /categories
* 카테고리의 이름과 해당 카테고리 상품의 갯수의 목록을 가져옵니다.

### 응답 예시
```javascript
{
  categories:[{
    id:1,
    name:'a',
    quantity:3
  }]
}
```

## GET /items(/:categoryId)
* 상품의 목록을 가져옵니다. path에 categoryId를 줘서 해당 카테고리에 속하는 상품의 목록을 가져옵니다. (ex: /items/3)

### 응답 예시
```javascript
{
  items:[{
    itemId:3,
    name:'aaa',
    likes:5,
    purchases:3,
    minPrice:4000,
    maxPrice:6000
  }]
}
```

## GET /item
* path에 itemId를 주고 해당 아이템의 정보를 가져옵니다. (ex: /item/4)

### 응답 예시
```javascript
{
  item:{
    itemId:'1',
    name:'aaa',
    text:'this is aaa',
    likes:6,
    purchases:4,
    options:[{
      optionId:2,
      name:'-a',
      price:3000
    }],
  }
}
```

## GET /search
* query에 keyword를 줘서 검색 결과에 해당하는 상품들을 가져옵니다. (ex: /search?keyword=aaa)

### 응답 예시
```javascript
{
  items:[{
    itemId:3,
    name:'aaa',
    likes:5,
    purchases:3
  }]
}
```

## POST /like
* body에 상품id를 줘서 해당 상품을 좋아요로 등록합니다.

### 요청 예시
``` js
input={
  itemId:3
}
output={
  message:'success'
}
```

## DELETE /like
* path에 상품id를 줘서 해당 상품의 좋아요 등록을 취소합니다.

### 응답 예시
```js
{
  message:'success'
}
```

## GET /mylikes
* 내가 좋아요 등록한 상품들의 목록을 가져옵니다.
### 응답 예시
```js
{
  items:[{
    itemId:3,
    name:'aaa',
    likes:5,
    purchases:3
  }]
}
```

# Cart

## GET /cart
* 현재 카트에 담긴 목록을 가져옵니다. 없다면 빈 카트를 만듭니다.

###응답 예시
```js
{
  items:{
    text:'aaa-a',
    price:2000,
    quantity:3
  }
}
```
## POST /cart
* 상품 옵션 id와 양을 request의 body에 보내 카트에 담습니다.

### 요청 예시
```javascript
input = {
  optionId:2,
  quantity:3
}

output = {
  message:'success'
}

``` 

## PATCH /cart
* 상품 옵션 id와 양을 request의 body에 보내 카트에 담겨져있는 상품의 양을 바꿉니다.

### 요청 예시
```javascript
input = {
  optionId:2,
  quantity:3
}

output = {
  message:'success'
}
``` 
## DELETE /cart
* 상품 id를 path에 담아 보내 해당 상품을 카트에서 제거합니다.

### 응답 예시
```javascript
{
  message:'success'
}
```

## POST /purchase
* 요청의 body에 주소,전화,환불받을계좌를 입력하고 현재 카트에 들어있는 물품들을 구매합니다.
* Authentication Header로 로그인 여부 및 사용자 확인.
* 구매 물품들은 서버의 카트에 있음.

### 요청 예시
```js
input = {
  address:"somewhere",
  phone:'000-0000-0000",
  account:'00000000'
}
output={
  data:{
    total:40000,
    orderId:1
  }
}
```

# Mypage

## GET /myinfo
* 이메일, 주소, 전화 등 개인 정보를 가져옵니다.

### 응답 예시

```js
{
  email:'a@b.c',
  address:'somewhere someplace',
  phone:'000-0000-0000'
}
```
## GET /myorders
* 내 주문목록을 가져옵니다. (현재 카트 제외)

### 응답 예시

```js
{
  orders:[{
    orderId:3,
    createdAt:'2020-03-04 04:04:04',
    price:40000,
    status:'배송준비중'
  }]
}
```

## GET /myorder
* path로 orderId를 주고 해당 주문을 가져옵니다.

### 응답 예시

```js
{
  order:[{
    name:'aaa-a',
    price:3000,
    quantity:4
  }],
  totalPrice: 1200,
  state:'배송중'
}
```
## PATCH /myinfo
* body에 수정하려는 정보를 담아 보냅니다. 바뀐 정보를 받습니다.

### 요청 예시
```js
input={
  address:'new address'
}
output={
  email:'a@b.c',
  address:'somewhere someplace',
  phone:'000-0000-0000'
}
```

# Auth

## POST /login
* username과 비밀번호를 body로 보내 로그인을 시도합니다.

### 요청 예시
```js
input = {
  username:'useruser',
  password:'secretwords1!'
}

output = {
  accessToken:'accesstokenbyjwt'
}
```

## POST /signup
* 회원가입에 필요한 정보들을 body로 보내 회원가입을 시도합니다.

###요청 예시
```js
input = {
  username:'useruser',
  password:'secretwords1!',
  email:'a@b.c',
  address:'somewhere someplace',
  phone:'000-0000-0000'
}

output = {
  message:'success'
}
```