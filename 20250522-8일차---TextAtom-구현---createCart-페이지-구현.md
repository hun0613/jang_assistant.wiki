## TextAtom 구현
### TitleTextAtom
underline 옵셥을 통해 밑줄 유무를 설정하도록 설계
### DescriptionTextAtom
회색 색상의 설명 전용 텍스트

### PageTemplate
<img width="311" alt="image" src="https://github.com/user-attachments/assets/e683dfff-5c18-4a6d-b2f8-ed61bb6349f3" />

위 형태의 타이틀과 설명 텍스트를 props로 받고, 높이와 padding값을 통일시키기 위해서 템플릿으로 설계
-> 이를 통해 각 페이지 개발 생산성 향상

## React-Hook-Form 적용
부모컴포넌트에서 그 페이지 폼에서의 데이터 값들을 정의하고, 각 input 컴포넌트 props로 연결시켜 저장하는 방식으로 설계.
이렇게 할때 useForm의 기능을 활용하면 깔끔한 아키텍처로 설계할 수 있다고 판단.

리랜더링 또한 효율적인 측면이 많다고 생각함.