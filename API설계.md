## API설계

#### 사용자 (/api/user)

#### 아티클 (/api/articles)


| NO  |    URL     | METHOD |                              BODY                               |     RETURN      |   DESC    |
|:---:|:----------:|:------:|:---------------------------------------------------------------:|:---------------:|:---------:|
|  1  |     /      |  POST  | url, titleOg, imgOg, review, reviewHide, hashtag, articleFolder | "북마크를 저장했습니다."  |  북마크 생성   |
|  2  |  /signed   |  GET   |                                                                 |  (로그인) 전체 게시글   | 전체 게시글 조회 |
|  3  |     /      |  POST  |                      name, title, content                       |     게시글 정보      |  게시글 작성   |
|  5  |  /:postId  | PATCH  |                      name, title, content                       |     게시글 정보      |  게시글 수정   |
|  6  |  /:postId  | DELETE |                                                                 |       메세지       |  게시글 삭제   | 

#### 아티클 폴더 (/api/articlefolder)

#### 검색 (/api/search)

#### 메인 페이지 (/api/mypage)

#### 알람(웹소켓) (/api/alarm)