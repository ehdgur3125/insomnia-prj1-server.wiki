# Main
## GET /categories
* 카테고리의 이름과 해당 카테고리 상품의 갯수의 목록을 가져옵니다.

```javascript
{
  data:{
    categories:[{
      name:'a',
      quantity:3
    }]
  },
  message:'success'
}
```

## GET /items(/:categoryId)
* 상품의 목록을 가져옵니다. path에 categoryId를 줘서 해당 카테고리에 속하는 상품의 목록을 가져옵니다.

```javascript
{
  data:{
    items:[{
      itemId:3,
      name:'aaa',
      likes:5,
      purchases:3
    }]
  },
  message:'success'
}
```

## GET /item

## GET /search

# Cart

## POST /cart

## PATCH /cart

## DELETE /cart

## POST /purchase

# Mypage

## GET /myinfo

## GET /myorders

## GET /myorder

## PATCH /myinfo

# Auth

## POST /login

## POST /signup