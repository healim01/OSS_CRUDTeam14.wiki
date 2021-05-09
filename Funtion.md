편의점 재고 관리 프로그램 
===================

함수 설명
--------

typedef struct{
    int type; // 제품 종류 ( 1. 음료  2. 과자  3. 라면  4. 밥,죽 )
	char name[60]; // 제품 이름
	int price; // 제품 가격
	int wight; // 제품 무게 
    int count; // 제품 개수
} Product;


int selectMenu();<br>
<img width="257" alt="스크린샷 2021-05-09 오후 4 40 03" src="https://user-images.githubusercontent.com/79801529/117564190-d7d51f00-b0e5-11eb-80e2-03feae0e2299.png"> <br>


int createProduct(Product *p); <br>
<img = "스크린샷 2021-05-09 오후 8.18.43" , width = "500">
여기

int updateProduct(Product *p); <br>
<img width="426" alt="스크린샷 2021-05-09 오후 4 49 01" src="https://user-images.githubusercontent.com/79801529/117564345-8d07d700-b0e6-11eb-8170-eabb0807cb45.png">


void listProduct(Product *p[],int num);

void managerStore(Product *p[], int num);