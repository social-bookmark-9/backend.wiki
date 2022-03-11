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
    "review": "재미있었습니다.",
    "reviewHide": false,
    "hashTag": { "IT", "과학", "문화" },
    "articleFolder": "IT모음"
}
```

#### RESPONSE
```json
{
    "message": "북마크를 저장했습니다."
}
```

#### ERROR
```json
{
    "message": "올바른 URL형식이 아닙니다. (url)"
    "message": "잘못된 입력입니다. (titleOg)"
    "message": "잘못된 입력입니다. (imgOg)"
    "message": "잘못된 입력입니다. (hashTag)"
    "message": "잘못된 입력입니다. (articleFolder)"
}
```

<br/>

### **PATCH** 아티클 수정
```
http://localhost:8080/api/articles/{article.ID}
```

#### BODY (JSON)
```json
{
    "url": "www.naver.com",
    "titleOg": "네이버",
    "imgOg": "www.naver.com",
    "review": "재미있었습니다.",
    "reviewHide": false,
    "hashTag": [ "IT", "과학", "문화" ],
    "articleFolder": "IT모음"
}
```

#### RESPONSE
```json
{
    "message": "북마크를 저장했습니다."
}
```

#### ERROR
```json
{
    "message": "올바른 URL형식이 아닙니다. (url)"
    "message": "잘못된 입력입니다. (titleOg)"
    "message": "잘못된 입력입니다. (imgOg)"
    "message": "잘못된 입력입니다. (hashTag)"
    "message": "잘못된 입력입니다. (articleFolder)"
}
```