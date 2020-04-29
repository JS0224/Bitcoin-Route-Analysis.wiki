### What is Bitcoin
Made by Nakamoto Satoshi in 2008. The characteristics : De-centralization, Anonymous, Transparency.

### Information in Blocks
[Block structure](https://en.bitcoin.it/wiki/Block)
|Field|Description|Size|
|------|------------------------------------|---|
|Magic no|value always 0xD9B4BEF9|4 bytes|
|Blocksize|number of bytes following up to end of block|4 bytes|
|Blockheader|consists of 6 items|80 bytes|
|Transaction counter|positive integer VI = VarInt|1 - 9 bytes|
|Transactions|the (non empty) list of transactions| <Transaction counter>-many transactions|

#### Block Header
1. version (4B) - 버전
2. previous block hash (32B) - 기존 블록 정보(해시)
3. merkle root hash (32B) - 블록 내 transaction 정보를 다 합친것 : 하나의 transaction에 변화가 있으면 바뀐다
4. time (4B) - Unix Time 기준. 모든 노드의 시간이 같다고 볼 수 없기 때문에, 다른 노드들과 2시간 이내의 차이 허용
5. bits (4B) - 작업 난이도
6. nonce (4B) - 유일하게 정해져 있지 않음. 마이너 입장에서 nonce의 값을 증가시켜 가면서 hash에 입력.  bits 보다 작은 값이 나오도록 함. 그러면 그 때 설정된 nonce가 확정되고 블록에 추가됨.

ref : 
[블록헤더-헤시넷](http://wiki.hash.kr/index.php/%EB%B8%94%EB%A1%9D%ED%97%A4%EB%8D%94)  
[What's in a Bitcoin Block](https://medium.com/better-programming/whats-in-a-bitcoin-block-41d0a5d1472f)

#### Transactions
[사이트 참고](https://en.bitcoin.it/wiki/Transaction)
핵심은, 한 블록 안에 여러개의 input 과 output이 혼재 돼있다는 것.


### Wallets vs Address
* private key -> public key -> bitcoin adress (역 방향은 불가능하다)

* Wallet - address의 집합. 

* Address는 bitcoin wallet app을 통해서 매번 새로 생성 가능하다. 그리고 매번 새로 생성하는 걸 권장하는데, 이는 추적을 피하기 위함(https://thenextweb.com/hardfork/2018/11/05/bitcoin-address-explained/)

* 비유를 하자면, address는 private key 이고 wallet 은 열쇄 꾸러미 [[사이트]](https://hackernoon.com/crypto-wallet-vs-address-54f7fb980bd3)


[[ORelly]](https://www.oreilly.com/library/view/mastering-bitcoin/9781491902639/ch05.html)  
[[거래 관련 설명]](https://steemit.com/kr/@feyee95/7-1)  
[[거래 코드]](https://hamait.tistory.com/958)  