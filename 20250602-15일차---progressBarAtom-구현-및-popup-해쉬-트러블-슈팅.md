## ProgressBarAtom
처음설계에서는 다음과 같은 옵션을 고려했다.
* progressBar의 용도가 타이머의 역할인지, 진행상황을 보여주는 바의 형태인지
* Bar에 아이콘 버튼을 보여줄 것인지
* 진행율 수치를 보여줄 것인지

그래서 다음과 같은 props를 전달받아 커스터마이징 하기로 결정했다.

```jsx
type ProgressBarAtomProps = {
  rate: number;
  animationDuration?: number; // in milliseconds
  showIcon?: boolean;
  showRate?: boolean;
} & JSX.IntrinsicElements['div'];
```

`animationDuration`이 undefined가 아니라면 이 프로그레스바의 용도는 타이머이다.<br />
0부터 100까지 몇 초동안 게이지가 채워지게 될지를 결정한다.

`showIcon`과 `showRate`값이 true라면 아이콘버튼과 진행율 수치가 표시된다.

다만 showRate과 showIcon값에 따라 요소들이 겹치지 않기 하기 위해 설정했던 margin값과 transform값을 조건에 따라 분기해 줄 필요가 있었다.
```jsx
return (
    <div className={mergeClassNames('w-full relative', { 'mt-7': showRate }, className)} {...rest}>
      <div className="w-full rounded-full bg-grayBtnColor/30 h-4"></div>
      <div
        className={mergeClassNames('absolute top-0 left-0 rounded-full bg-pointColor h-4 w-0')}
        style={{
          width: `${width}%`,
          transitionDuration: `${animationDuration || 800}ms`,
          transitionTimingFunction: !!animationDuration ? 'linear' : 'ease-in-out',
        }}
      >
        <div className="relative w-full h-full flex justify-center items-center">
          <div
            className={mergeClassNames('w-fit h-fit absolute -right-4 -top-9 flex flex-col justify-center items-center', {
              '-top-[8px]': !showRate,
            })}
          >
            {showRate && <div className="w-fit text-pointColor text-lg text-center">{`${rate}%`}</div>}
            {showIcon && (
              <div className="w-8 h-8 p-1  rounded-full aspect-square shadow-icon bg-white flex justify-center items-center">
                <Image src={'/images/logo.png'} width={20} height={40} alt="logo" />
              </div>
            )}
          </div>
        </div>
      </div>
    </div>
  );
```

### 트러블슈팅
Tailwind는 기본적으로 정적 스타일 라이브러리다.

즉, 속성으로 들어가는 클래스네임을 동적으로 부여하는 것은 다양한 사이드 이펙트를 야기할 수 있다.

프로그레스바 특성 상, 수치에 따라 width값을 동적으로 부여해줘야 하는데, 이 부분이 tailwind에 직접적으로 삼항연산자 등을 사용했을 때, 동작하지 않았다.

그래서 직접 inline style로 동적으로 들어갈 width값과 트렌지션 속성을 부여해줬다.

그리고, Timer로 사용할 때 처음 랜더링 시 프로그래스바의 게이지가 바로 100%로 차있는 이슈가 발생했다.

w-0 클래스가 항상 적용되어 있고, 동시에 인라인 스타일로 `width: ${rate}%`를 주면
최초 렌더링 시 이미 width가 ${rate}%로 설정되어 있기 때문에
브라우저는 "width가 변했다"고 인식하지 않아 트랜지션이 발생하지 않는다.

그래서 프로그래바 아톰 컴포넌트 내부에서 width값에 대한 상태를 만들어서 초기값을 0으로 주고 useEffect에 걸어 rate가 변경될 때마다 width값도 변경되게 해주었다.
```jsx

const ProgressBarAtom: React.FC<ProgressBarAtomProps> = (props) => {
  const { rate, animationDuration, showIcon = false, showRate = false, className, children, ...rest } = props;

  const [width, setWidth] = useState(0);

  useEffect(() => {
    setWidth(rate);
  }, [rate]);

```

## PopupAtom 해시 값 트러블 슈팅
문제는 모달이 켜진 상태에서 새로고침을 했을 시 해시값이 그래도 남아있는 문제였다.

의도된 로직은 모달이 켜졌을 때, 해당 모달 ID값의 해시가 붙는 걸 의도했다.

모달이 꺼져있는데도 해시가 붙어있다면 이 부분은 잘못된 로직이다.

이를 해결하기 위해 RouteHandler라는 걸 만들어서 최조 진입 시나 페이지 새로고침 시 해시가 자동으로 삭제되도록 개선시켜주었다.

```jsx
'use client';

import { getWindow } from '@/utils/domUtil';
import { useEffect } from 'react';

const RouteHandler = (): JSX.Element => {
  useEffect(() => {
    const window = getWindow();
    if (window) {
      const clearHash = (): void => {
        const url = new URL(getWindow()?.location.href || '');
        if (url.hash) {
          window.history.back();
        }
      };
      // 뒤로가기, 앞으로 가기
      window.addEventListener('popstate', clearHash);

      // 초기 마운트시 실행
      clearHash();

      return () => {
        window.removeEventListener('popstate', clearHash);
      };
    }
  }, []);

  return <></>;
};

export default RouteHandler;

```

최초 랜더링 시나 페이지 새로고침 시 그리고 뒤로가기, 앞으로 가기를 통해 해시가 있는 페이지로 접근할 경우 해시가 없는 이전페이지로 back()을 해줘서 해시를 없애주는 로직이다.


## createCart에서 shopping 페이지로 이동할 때 로직 설계
현재 데모버전에서는 장바구니 생성페이지에서 작성한 내용이 localStorage에 저장된다.

브라우저나 앱을 벗어나도 데이터를 유지시키기 위해서다.

하지만, shopping페이지에서 페이지 타이틀로 들어갈 부분을 localStorage에 저장된 title값으로 가져오려고 했는데, 그렇게 되었을 때 최초 설계한 아키텍처인 app page에서 페이지의 레이아웃과 배치를 담당한다는 원칙이 깨지게 된다.

왜냐하면, page 단에서 localStorage에 접근해야하는데 이렇게 되면 클라이언트 환경에서 접근해야하기 때문에 서버컴포넌트로 사용할 수 없다.

그래서 localStorage의 역할이 무엇인가를 고민해보았다.

내린 결론은 장바구니 생성 페이지의 데이터를 유지시키기 위해서이다.

그렇다면, shopping페이지에서 그냥 /shopping 라우트로 접근해서 로컬스토리지에 있는 정보들을 가져온다는 것은 적절하지 않다고 생각햇다.

그 이유는 보통 특정 상세페이지에 접근할 때 쿼리스트링의 id값으로 데이터를 불러오기 때문이다.

물론 지금 DB에서 데이터를 가져오지 않지만, 데모버전 이후 정식버전을 개발할 때 기본 아키텍처를 갖추고 있는 것이 작업하기 더 수월할 것으로 판단했다.

그래서 StartShoppingGuideModal에서 shopping페이지로 route.push할 때 쿼리스트링으로 타이틀 값을 넘겨주었다.
(아마, 추후 정식버전에서는 id값을 넘겨줄 예정이다.)

그리고 shopping페이지는 Next.js의 동적 라우팅 방식을 사용해서 서버환경에서 title값을 가져올 수 있도록 하였다.

이렇게 되면 shopping page단에서 localStorage에 접근하지 않고 title값을 가져올 수 있고, 처음 세웠던 page단에서 레이아웃의 골격과 배치를 담당한다는 원칙도 깨지지 않을 수 있다.