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

## CreateCart 데이터 저장 로직 구현