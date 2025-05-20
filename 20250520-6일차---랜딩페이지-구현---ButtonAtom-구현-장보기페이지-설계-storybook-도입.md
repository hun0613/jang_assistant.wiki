### 랜딩페이지 이슈
* 하단 "데모버전 체험하기" 버튼을 sticky로 적용하여 화면 하단에 고정되어 있고, 맨 아래 Ending 컴포넌트의 제자리에 도달했을 시 자연스럽게 묻혀가길 원했다.

하지만, EndingComp 내에 Button이 있었고, sticky는 EndingComp의 영역에만 적용되는 이슈가 발생, 스크롤을 상단으로 올렸을 때 버튼이 더 이상 위로 올라가지 않고, 스크롤되는 문제가 발생했다.

이를 해결하기 위해 button을 따로 page로 빼서 sticky가 전체 영역을 잡을 수 있도록 하였다.
이렇게 했을 때 문제점이 컴포넌트의 배치의 역할만 가지고 있는 page단에서 해당 버튼을 클릭했을때의 이벤트를 처리해야된다는 점이었는데, 이를 해결하기 위해 버튼은 GotoServiceButtonComp라는 컴포넌트로 따로 빼서 라우팅이나 onClick시 발생하는 모든 로직은 해당 컴포넌트에서 처리하도록 구현하였다.


### ButtonAtom
기획 상 등장하는 버튼은
1. 포인트색상의 버튼
2. 회색색상의 버튼
3. disabled일 때의 버튼
4. 사이즈 (full or not full)

이렇게 3가지이다.

다만, 한가지 추가될 점이 소셜로그인 버튼이다.
소셜로그인은 좌측에 소셜로그인 로고가 있고, 소셜 종류에 따라 색상이나 테두리 여부가 다르다.

하지만, 어떤 소셜로그인이 추가될 지 모르기때문에 이를 enum으로 정의해놓기에는 오버엔지니어링이라고 생각했다.

그래서, 소셜로그인의 경우 className을 props로 받아 상황에 맞게 커스터마이징할 수 있도록 하였고,
기본적으로는 위의 4가지 조건 및 이미지 추가여부에 대해 옵션을 설정할 수 있도록 설계했다.

```jsx
import { mergeClassNames } from '@/utils/domUtil';
import Image from 'next/image';

export enum BUTTON_COLOR {
  POINT = 'POINT',
  GRAY = 'GRAY',
}

export type ButtonAtomProps = {
  imageSrc?: string;
  color?: BUTTON_COLOR;
  full?: boolean;
} & JSX.IntrinsicElements['button'];

const ButtonAtom: React.FC<ButtonAtomProps> = (props) => {
  const { imageSrc, color = BUTTON_COLOR.POINT, full = false, children, className, disabled, ...rest } = props;

  return (
    <button
      type="button"
      className={mergeClassNames(
        'px-6 py-5 bg-pointColor text-white text-xl leading-none rounded-xl relative flex justify-center items-center',
        {
          'bg-grayBtnColor text-white': color === BUTTON_COLOR.GRAY,
          'w-full': full,
          'bg-disabledBtnColor pointer-events-none': disabled,
        },
        className,
      )}
      {...rest}
    >
      {!!imageSrc && <Image src={imageSrc} className="absolute left-5" width={30} height={40} alt="logo" />}
      {children}
    </button>
  );
};

export default ButtonAtom;

```

### 데모버전에 대한 범위 재설정
기존 랜딩페이지 / 장보기 페이지 구현에서 랜딩페이지 / 장바구니 생성페이지 / 장보기 페이지 로 확대하려고 한다.

기존 범위에서 문제가 되었던 점은 장보기 품목 추가 후 제거하기 위해 또 UI를 추가해야된다는 점이다.
그리고 장보기페이지에서는 상단에 장바구니 이름이 표시되는데 그 부분을 어떻게 처리할지도 문제였다.

그래서 장바구니 생성페이지도 함께 데모버전에 추가하여 생성 후 저장 버튼은 장보기 시작 버튼으로 바꿔 바로 5초뒤 장보기 시작 모달이 뜨고 장보기 페이지로 이동하는 흐름으로 구현하려고 한다.


### StoryBook 도입
Atom을 설계하다보니 옵션 설계에 따른 결과물을 바로바로 보기가 힘들었다.
하나하나 컴포넌트에 넣어서 결과물을 확인해야 했다.

그래서 이 부분을 개선하고자 Storybook을 도입하여 Atom 설계의 생산성을 향상시켜보기로 했다.
Storybook은 옵션에 따라 바로바로 확인이 가능하고, 추후 Atom에 대한 정보를 확인하기에도 훨씬 더 빠르고 수월하기 때문이다.

```
npx storybook@latest init
```
이 때, tailwind 속성이 storybook에 반영되지 않는 이슈가 있었다.

이는 .storybook에 preview.ts파일에

```
import '../src/app/globals.css';
```
global.css를 불러와주면 적용된다.