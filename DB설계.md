### DB 종류
RDB / NoSQL이 있다.
SQL은 Structured Query Language라고 한다.  
1. DB와 DBMS의 차이점 [[참고 사이트]](https://khanrc.tistory.com/entry/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4%EC%9D%98-%EB%B6%84%EB%A5%98%EC%99%80-%EC%A2%85%EB%A5%98)
2. RDB 와 noSQL의 장단점 [[참고 사이트]](https://ourcstory.tistory.com/30)
3. 결론! -> RDB (그 중에서 MariaDB - 공짜고, 속도도 빠르고, 나중에 라이센스 문제도 없고)
4. 마리아 db 설치 방법 [[사이트]](https://freestrokes.tistory.com/90)

### Structure 설계
< 도움되는 정보 >
1. datatype [[사이트]](https://ra2kstar.tistory.com/82)
2. maria DB 명령어 모음[[사이트]](https://velog.io/@kjh1551/Maria-DB-%EB%AA%85%EB%A0%B9%EC%96%B4-%EB%AA%A8%EC%9D%8C)

**각 Table 이름과 들어갈 데이터**  
< Block > 
|Field|Data Type|Explanation|
|------|---|---|
| id | INT primary key | 높이이자 id |
| hash | varchar 64 | block hash |
| time | int | 시간 |
| n_tx | int | transaction 갯수 |
|others | json | 나머지 데이터 전부 | 

< 명령어 >
CREATE TABLE Blocks(
        id INT PRIMARY KEY,
	hash varchar(64),
	time INT,
	n_tx INT,
	others json
);

  
< Transaction >
|Field|Data Type|Explanation|
|------|---|---|
| transaction_hash | varchar  64 | transaction hash |
| time | int | time of block where transaction is in |
| block_height | int | height of block where transaction is in |
| idx_in_block | int | index of transaction in certain block |
| input | BIGINT | sum of whole input balance |
| output | BIGINT | sum of whole output balance |
| fee | BIGINT | 수수료 |
| others | json | 다른 데이터(input, out 데이터를 보유하기 위함이 큼)

CREATE TABLE Transactions(
	transaction_hash varchar(64),
	time int,
	block_height int,
	idx_in_block int,
	input_balance BIGINT, 
	output_balance BIGINT, 
	fee BIGINT,
	others json
);

< Address >
|Field|Data Type|Explanation|
|------|---|---|
| addr | varchar 64| address | 
| transaction | varchar 64 | transaction의 배열|
| block | int | transaction 이 등장한 블록|
| balance | BIGINT | 이 addr이 받거나 보낸 금액 | 
| is_input | Boolean | input으로 쓰였는지, out인지 : input이면 true, 아니면 false| 

CREATE TABLE Addresses(
	addr varchar(64),
	transaction_hash varchar(64),
	block_height int,
	balance BIGINT,
	is_input Boolean
); 

### 인덱싱
CREATE INDEX IDX_BLOCK_ICR ON Addresses (block_height);  
CREATE INDEX IDX_BLOCK_ICR ON Transactions (block_height);  
CREATE INDEX IDX_BLOCK_ICR ON Blocks (id);  
[[관련 사이트]](https://jojoldu.tistory.com/243)  