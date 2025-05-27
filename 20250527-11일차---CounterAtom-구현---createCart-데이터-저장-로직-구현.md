## CounterAtom
우선, Counter의 +,-버튼을 ButtonAtom을 활용해서 구현하고 싶었지만, ButtonAtom에 비해 스타일이 다른 점(정사각형 비율을 유지), 그리고 Atomic패턴을 유지하기 위해 Counter덩어리를 Atom으로 가져가기로 판단했기 때문에 ButtonAtom을 사용하지 않고, Atom파일 내에서 따로 CounterButton을 정의해줬다.

-> 이 부분은 +,-버튼을 개별적으로 사용하는 부분이 없고, Counter 덩어리를 재활용하는 곳이 많기 때문에 내린 결정이다.

Counter는 control객체를 props로 받아 fieldName과 useForm의 setValue를 가지고 값을 설정한다.

```jsx
import { UseFormSetValue } from 'react-hook-form';
import ButtonAtom from '../buttons/ButtonAtom';
import { mergeClassNames } from '@/utils/domUtil';

type CounterAtomProps = {
  control: {
    fieldName: string;
    setValue: UseFormSetValue<any>;
  };
  value: number;
} & JSX.IntrinsicElements['div'];

const CounterAtom: React.FC<CounterAtomProps> = (props) => {
  const { control, value, className, ...rest } = props;
  const { fieldName, setValue } = control;

  const handleDecrease = () => {
    if (value > 1) {
      setValue(fieldName, value - 1);
    }
  };
  const handleIncrease = () => {
    setValue(fieldName, value + 1);
  };

  return (
    <div className={mergeClassNames('w-full flex justify-between items-center', className)} {...rest}>
      <CounterButton onClick={handleDecrease} disabled={value <= 1}>
        -
      </CounterButton>
      <span className="text-2xl p-2 rounded-xl text-fontColor w-40 text-center mx-5 bg-bgColor">{value}</span>
      <CounterButton onClick={handleIncrease}>+</CounterButton>
    </div>
  );
};

export default CounterAtom;

type CounterButtonProps = {} & JSX.IntrinsicElements['button'];

const CounterButton: React.FC<CounterButtonProps> = (props) => {
  const { children, disabled, className, ...rest } = props;

  return (
    <button
      {...rest}
      type="button"
      className={mergeClassNames(
        'text-2xl w-9 text-white aspect-square rounded-lg pt-1 leading-none bg-pointColor flex justify-center items-center',
        {
          'bg-disabledBtnColor pointer-events-none': disabled,
        },
      )}
    >
      {children}
    </button>
  );
};


```

이렇게 했을 때, 역시 Counter Value의 값을 올리고 내리고의 책임은 이 CounterAtom에 있는 것이고, 사용하는 컴포넌트 입장에서는 값의 저장에 대한 로직에만 집중할 수 있게 된다.

## Form관련 트러블슈팅
모달 내 Form에서 submit을 했을 때, 페이지가 리로드 되는 이슈가 발생했다. <br/>
아키텍처 상 CreateCartFormComp에서 form으로 전체를 감싸고 있고, 내부에 AddCartItemModalComp가 form을 또 쓰고 있었다. <br />
그래서 form이 중첩되는 바람에 HTML 기본동작이 정상적으로 작동하지 않았고, 페이지가 리로드되는 문제가 발생했던 것이다.

이 부분을 해결하기 위해 구조를 바꿔줬다.

원래는 쓰이는 컴포넌트에서 모달 컴포넌트를 넣어줬는데, 페이지 최상단 컴포넌트에서 useForm을 정의해서 모달 컴포넌트를 넣어주고, 모달을 활성화시키는 곳에 handleOpen을 넘겨주는 식으로 구조를 개선했다.

이렇게 되었을 때, 모달은 항상 페이지 최상단 컴포넌트에 모이게 되고, 최상단 컴포넌트는 내부적인 컴포넌트 배치 및 모달 랜더링의 역할을 담당하게 된다.

(최상위 컴포넌트의 역할과 책임 고려 필요)

그래서 좀 더 개선해보았는데,
현재 usePopup에 의해 팝업이 열리면 uri에 해시값이 추가되는 형식임.

그래서 page.tsx에 modalComp를 두고 여기 안에서 그 페이지에서 열리는 모든 모달을 관리할 거임.

그리고, 모달을 여는 트리거 함수 부분에서 해당 모달 id값으로 해시를 추가함.

그러면 모달에서는 uri를 보고있다가 변경되었을 때를 감지하고 해시 id값과 본인 모달의 id가 동일할 경우 모달을 열어주는 구조로 개선함.

수정도 동일하게 uri를 활용 => 해당 id값을 쿼리 파라미터로 넣어서 해당 값을 가져오는 방식

-----
근데 이렇게 했을 때, 추적하기가 쉽지않을 수 있겠다는 생각을 했다.

모달을 이렇게 따로 관리하고 내부적으로 컴포넌트 구조가 복잡해졌을 때, 이게 어디서 쓰이는 모달이었지..?라는 의문이 들수도 있다. <br />
그리고 usePopup에서 handleOpen시 해시를 추가해주고 있는데, 트리거 부분에서 다시 해시를 추가해주는거는 충돌 가능성이 있었다.

그래서! 생각해보니 내부 모달에서 useForm을 통해 상태관리만 하고, form태그만 안쓰면 되지 않나라는 생각을 했다.

물론 onSubmit이나 handleSubmit같은 form태그의 기능을 쓰지 못해서 좀 아쉽긴하지만, 이 부분은 따로 onClick으로 걸어서 간단하게 구현할 수 있는 부분이다.

이렇게 함으로써, 쓰이는 곳에서 모달을 불러온다라는 원칙도 유지하고 props drilling도 방지할 수 있어서 최선의 선택이라고 생각한다.


## CreateCart 데이터 저장 로직 구현