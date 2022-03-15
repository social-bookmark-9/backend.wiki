## API설계

- [유저](#유저)
- [아티클](#아티클)
- [아티클 폴더](#아티클-폴더)
- [검색 페이지](#검색-페이지)
- [상세 페이지](#상세-페이지)
- [마이 페이지](#마이-페이지)
- [알람](#알람)

<br/>
<br/>

## 아티클

### **GET** 특정 아티클 조회
```
http://localhost:8080/api/articles/{id}
```

#### BODY (JSON)
```json
{ }
```

#### RESPONSE
```json
{
  "status": true,
  "message": "아티클 조회 성공",
  "data": {
    "hashtag1": "IT",
    "hashtag2": "과학",
    "hashtag3": "이직",
    "titleOg": "이직하는 꿀팁",
    "contentOg": "매년 이직하는 개발자의 인터뷰",
    "reivew": "이직 초보들은 필독!!",
    "reviewHide": false,
    "readCount": 1
  }
}
```

#### ERROR (실제 오류 메세지에서 괄호안 내용은 생략됩니다)
```json
{
  "message": "올바른 URL형식이 아닙니다. (url)",
  "message": "titleOg가 없습니다. (titleOg)",
  "message": "imgOg가 없습니다. (imgOg)",
  "message": "contentOg가 없습니다. (contentOg)",
  "message": "한 개 이상의 태그를 선택해야 합니다. (hashtag)",
  "message": "아티클 폴더를 반드시 선택해야 합니다. (articleFolder)"
}
```

<br/>

### **POST** 아티클 생성
```
http://localhost:8080/api/articles
```

#### BODY (JSON)
```json
{
  "url": "www.naver.com",
  "titleOg": "네이버",
  "imgOg": "www.naver.com",
  "contentOg": "네이버 좋아요",
  "hashtag1": "IT",
  "hashtag2": "과학",
  "hashtag3": "이직",
  "articleFolder": "IT모음"
}
```

#### RESPONSE
```json
{
  "status": true,
  "message": "아티클 추가 성공",
  "data": ""
}
```

#### ERROR (실제 오류 메세지에서 괄호안 내용은 생략됩니다)
```json
{
  "message": "올바른 URL형식이 아닙니다. (url)",
  "message": "titleOg가 없습니다. (titleOg)",
  "message": "imgOg가 없습니다. (imgOg)",
  "message": "contentOg가 없습니다. (contentOg)",
  "message": "한 개 이상의 태그를 선택해야 합니다. (hashtag)",
  "message": "아티클 폴더를 반드시 선택해야 합니다. (articleFolder)"
}
```

<br/>

### **PATCH** 아티클 수정
```
http://localhost:8080/api/articles/{articleId}
```

#### BODY (JSON)
```json
{
  "review": "이직에 정말 유익했습니다.",
  "reviewHide": true,
  "hashtag1": "IT",
  "hashtag2": "과학",
  "hashtag3": "이직",
  "articleFolder": "이직 꿀팁"
}
```

#### RESPONSE
```json
{
  "status": true,
  "message": "아티클 수정 성공",
  "data": ""
}
```

#### ERROR (실제 오류 메세지에서 괄호안 내용은 생략됩니다)
```json
{
  "message": "한 개 이상의 태그를 선택해야 합니다. (hashtag)",
  "message": "아티클 폴더를 반드시 선택해야 합니다. (articleFolder)"
}
```

<br/>

### **PATCH** 아티클 리뷰 수정
```
http://localhost:8080/api/articles/review/{id}
```

#### BODY (JSON)
```json
{
  "review": "리뷰 내용"
}
```

#### RESPONSE
```json
{
  "status": true,
  "message": "아티클 리뷰 수정 성공",
  "data": {
    "review": "리뷰 내용"
  }
}
```

#### ERROR (실제 오류 메세지에서 괄호안 내용은 생략됩니다)
```json
{
  "message": "NOT NULL (review, 임시)"
}
```

<br/>

### **PATCH** 아티클 리뷰 가리기
```
http://localhost:8080/api/articles/reviewhide/{id}
```

#### BODY (JSON)
```json
{ }
```

#### RESPONSE
```json
{
  "status": true,
  "message": "리뷰 가리기 성공",
  "data": {
    "reviewHide": true
  }
}
```

#### ERROR (실제 오류 메세지에서 괄호안 내용은 생략됩니다)
```json
{ }
```