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
  "firstHashtag": "IT",
  "secondHashtag": "이직",
  "thirdHashtag": "개발",
  "articleFolder": "IT모음"
}
```

#### RESPONSE
```json
{
  "message": "링크가 추가되었습니다."
}
```

#### ERROR (실제 오류 메세지에서 괄호안 내용은 생략됩니다)
```json
{
  "message": "올바른 URL형식이 아닙니다. (url)",
  "message": "titleOg가 없습니다. (titleOg)"
  "message": "imgOg가 없습니다. (imgOg)"
  "message": "contentOg가 없습니다. (contentOg)"
  "message": "한 개 이상의 태그를 선택해야 합니다. (hashtag)"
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
  "firstHashtag": "IT",
  "secondHashtag": "이직",
  "thirdHashtag": "개발",
  "articleFolder": "이직 꿀팁",
}
```

#### RESPONSE
```json
{
    "message": "링크가 수정되었습니다."
}
```

#### ERROR (실제 오류 메세지에서 괄호안 내용은 생략됩니다)
```json
{
  "message": "한 개 이상의 태그를 선택해야 합니다. (hashtag)"
  "message": "아티클 폴더를 반드시 선택해야 합니다. (articleFolder)"
}
```