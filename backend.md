# 창고검색페이지
## ✔️ 백엔드 진행률
![짐캐리 백엔드진행도_김주연개인](https://user-images.githubusercontent.com/122768623/235558251-d7c934ea-6299-4e14-b0d5-578e06083320.jpg)

## ✔️ 창고검색 
 - REST 방식의 창고목록 조회, Criteria와 PageDTO를 이용해 페이징처리 구현
 - 필터 클릭 시 Ajax를 사용하여 비동기 방식으로 DB에서 저장된 필터에 해당되는 창고목록 조회
 - SearchDTO를 이용해 searchType과 keyword 검색 기준으로 창고의 지역별, 규모별, 순서별, 키워드 기능 구현
 - 4가지 필터 중복 가능 (지역별, 사이즈별, 순서별, 키워드)

### 📷 View
<details>
<summary> 창고검색 </summary>

![검색페이지](https://user-images.githubusercontent.com/122768623/235559002-2915c4a0-5fb9-404c-941a-c6e9579a713c.png)

</details>

# 창고 상세페이지

## ✔️  창고 상세페이지
 - Get 방식의 창고상세정보와 댓글 조회, Criteria와 PageDTO를 이용해 페이징처리 구현
 - REST 방식의 창고사진과 댓글 사진 불러오기
 - 창고예약하기 클릭시 POST방식으로 창고상세정보를 결제페이지로 넘겨줌

### 📷 View
<details>
<summary> 창고 상세페이지</summary>

![상세페이지](https://user-images.githubusercontent.com/122768623/235559935-999cde5b-b349-40ad-8c37-49edf6404ea1.png)

</details>