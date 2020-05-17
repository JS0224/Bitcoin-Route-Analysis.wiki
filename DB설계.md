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
| tx_n | int | transaction 갯수 |
|others | json | 나머지 데이터 전부 | 
CREATE TABLE Blocks(
	id INT PRIMARY KEY,
	hash varchar(64),
	time INT,
	tx_n INT,
	others json
);

  
< Transaction >
1. 해시  
2. tx_index(block 안에 없는 데이터)  
3. input (hash, value, n)  
4. output (value, hash) * n개 만큼   
5. block 
6. 수수료 있으면 좋음(총입력 - 총 출력(sum))

< Address >
1. hash160  
2. address  
3. n_tx  
4. total received  
5. total sent  
6. final balance  
7. array of transaction  
8. 등장한 block
9. 전체데이터