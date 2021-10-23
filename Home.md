### API 명세 도출

<hr>


### API 목록

#### Board
- GET /boards
- GET /board/:id
- GET /board/name
- POST /boards
- PUT /boards/:id
- DELETE /boards/:id

#### Auth
- GET /auth/me
- POST /auth/signup
- POST /auth/login

 <br>

## 1.1 글 조회 GET (Response 200)


#### 1.1-1전체 글 조회

#### /boards

Response

```
{
    [board,board...]
}
```

#### 1.1-2 글의 고유한 id값에 따른 글 조회

#### /boards/:id

Response

```
{
    board
}
```

#### 1.1-3 글의 작성자(name)에 따른 글 조회

#### /boards?name=:name

Response

```
{
    id,
    text,
    createdAt,
    userId,
    name
}
```

## 1.2 글 작성



#### Method - POST (Response 201)

#### /boards

Request

```
{
    text,
    name
}
```

Response

```
{
    id
    text
    createdAt
    userId
    name
}
```

## 1.3 글 수정

#### Method - PUT (Response 201)

<hr>

#### /boards/:id

Request

```
{
    text
}

```

Response

```
{
    id,
    text,
    createdAt,
    userId,
    name
}
```

## 1.4 글 삭제 DELETE (Response 204)

게시글의 고유한 값인 id를 요청해서 전체 게시글에서 전달받은 id와 다른 id값을 가지고 있는 글 들로 재배열 합니다.

#### /boards/:id


Auth
```
{
  name: string,
  password: string,
 
}

```

### 회원가입

POST /auth/signup

Request

```
{
   name, 
   email,
   password
}
```

Response
```
{
   token,
   username
}
```

### 로그인

POST /auth/login
Request
```
{
   name,
   password
   
}

```
Response
```
{
  token,
  name
}
``` 

GET /auth/me

```
{
   token,
   username
}
```


