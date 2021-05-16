## 2. 함수 기능

 * 기본 struct 정보 

typedef struct{ <br>
        int type; // 제품 종류 ( 1. 음료  2. 과자  3. 라면  4. 밥,죽 ) <br>
	char name[60]; // 제품 이름 <br>
	int price; // 제품 가격 <br>
	int wight; // 제품 무게 <br>
    int count; // 제품 개수 <br>
} Product; <br>
-> struct 함수를 통해 각 제품의 종류와 이름 가격과 무게를 저장한다. 

   #### 1) 메뉴 <br>
   <img width="450" alt="Convenience Store" src="https://user-images.githubusercontent.com/79801529/118387768-402e7e00-b65b-11eb-9956-c169ab9c1b2c.png"> <br>
    -> 편의점 재고관리 프로그램의 메뉴로 종료를 포함하여 선택 사항이 10가지의 메뉴로 구성되어있다

   #### 2) 추가 <br>
   <img width="450" alt="스크린샷 2021-05-16 오후 4 29 19" src="https://user-images.githubusercontent.com/74346290/118389270-1a59a700-b664-11eb-9c7f-e5bc4e5ab27f.png"> <br>
   -> 하나의 상품에 대한 종류/이름/가격/무게/재고에 대하여 추가하고 저장한다.

   #### 3) 수정 <br>
   <img width="450" alt="스크린샷 2021-05-16 오후 4 30 03" src="https://user-images.githubusercontent.com/74346290/118389284-2e050d80-b664-11eb-986f-e4d82cbd8049.png"> <br>
   -> 상품에 대해서 종류/이름/가격/무게/재고 개수에 대한 오류가 있을때 수정하여 저장할 수 있다. 

   #### 4) 삭제 <br>
   <img width="450" alt="스크린샷 2021-05-16 오후 4 33 11" src="https://user-images.githubusercontent.com/74346290/118389321-73c1d600-b664-11eb-889c-f1a423a14b55.png"> <br>
   -> 해당 상품을 삭제하여 목록 리스트에서 지울 수 있다. 


   #### 5) 저장 <br>
   <img width="450" alt="saveData" src="https://user-images.githubusercontent.com/74346290/118389442-f8145900-b664-11eb-8e7d-5a30d59e1693.png"> <br>
   -> 현재 편의점에 있는 재고들을 store.txt에 총 갯수, 상세 정보, 종류별 갯수로 분류하여 저장할 수 있다. 

   <img width="450" alt="스크린샷 2021-05-16 오후 4 41 02" src="https://user-images.githubusercontent.com/74346290/118389602-96a0ba00-b665-11eb-85d7-c864a8871359.png"> <br>
   -> 저장 메뉴 실행결과



   #### 6) 검색 <br>
       (1) 제품으로 검색  
   <img width="450" alt="searchName" src="https://user-images.githubusercontent.com/74346290/118389485-22661680-b665-11eb-9bef-c66d617ab5b0.png"><br>
   -> 저장한 이름으로 검색 할 수 있다. 

       (2) 제품 종류로 검색 
   <img width="450" alt="searchType" src="https://user-images.githubusercontent.com/74346290/118389493-25f99d80-b665-11eb-835d-dc9814fc7c29.png"> <br>
   -> 저장한 종류를 통해 검색 할 수 있다. 

       (3) 제품 가격으로 검색 
   <img width="450" alt="searchPrice" src="https://user-images.githubusercontent.com/74346290/118389495-28f48e00-b665-11eb-952f-9ed28f6b7523.png"> <br>
   -> 저장한 가격대(오천원)을 단위로 검색 할 수 있다. 

   #### 7) 재고관리 <br>
   <img width="450" alt="Pasted Graphic 14" src="https://user-images.githubusercontent.com/79801529/118387870-cf3b9600-b65b-11eb-8952-32bf0279fb3d.png"> <br>
   -> 현재 편의점 재고관리 프로그램에 저장한 프로그램에서 재고를 확인 할 수 있다. 

   #### 8) 종료 <br>
   <img width="450" alt="Convenience Store" src="https://user-images.githubusercontent.com/79801529/118387874-d1055980-b65b-11eb-95fe-ed30980b6dca.png"> <br>
   -> 종료 메뉴인 0 입력시 모든 실행이 종류된다. 


### -> 기술상세

  1. 사용기술 스택
   * C
   * Makefile

  2. 협업도구
   * Gitgub
   * Zoom
   * Replit

  3. IDE
   * Visual Studio Code
