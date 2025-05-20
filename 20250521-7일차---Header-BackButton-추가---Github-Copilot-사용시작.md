### Back Button
router back을 시켜주는 백버튼이 헤더에 표시되어야한다.
하지만, 랜딩페이지나 로그인 후 메인페이지에서는 필요없다.

일단, 그 전에 Header에 무지성으로 Back Button을 만들기에는 Header 내 배치만 담당하고 있는 역할과 책임에 맞지 않다고 판단했고, 이를 위해 BackButtonAtom을 만들어주었다.
위치는 페이지마다 달라질 수도 있기때문에 className으로 받고, 클릭 시 router back이 되는 로직을 이 Atom에 넣어주었다.

결론적으로 BackButtonAtom을 가져다가 쓰기만 하면, router back 기능까지 함께 쓸 수 있게 되어 따로 로직을 추가 구현하지 않아도 되는 효율을 얻게 되었다.


### Github Copilot
미쳤다... 이걸 왜 지금 써본거지...
AI chat 기능은 물론, 채팅 결과를 토대로 코드 자동완성 기능까지 제공한다...