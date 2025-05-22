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

## SectionAtom
페이지의 구성 상 섹션 블럭이 등장하는 경우가 많아서 공통된 패딩값을 가진 섹션 블록형태의 Atom을 만들어 주었다.

## LabelAtom
페이지마다 라벨의 형태가 똑같아서 Atom으로 설계하기로 결정.

옵션은 다음과 같다.
* 타이틀
* 설명 (없으면 undefined)
* 필수입력 유무(미입력 시 기본은 false) -> true일 경우 라벨옆에 '필수입력'문구가 표시된다.

## InputMolecule
React-Hook-Form을 사용해서 페이지의 form을 전체감싸는 부모컴포넌트에 useForm을 정의해서 관리할 거고, 각 input은 sectionAtom에 공통된 LabelAtom을 쓰고있기 때문에 이 Atom들을 조합해서 InputMolecule을 설계했다.

props는 LabelAtom과 동일하고(각 블럭의 타이틀과 필수유무, 설명 문구를 지정해야하기 때문에) children으로 input을 받기로 설계했다.

이렇게 되었을 때, 부모컴포넌트에서 useForm을 선언하고 register도 각 input에 바로 등록할 수 있어, 별도로 props를 내려주지 않고 재사용성을 향상시킬 수 있다.<br/>
그리고 각 input의 변경값을 변경 및 관리한다는 부모컴포넌트의 역할과 책임에도 부합하다고 생각.