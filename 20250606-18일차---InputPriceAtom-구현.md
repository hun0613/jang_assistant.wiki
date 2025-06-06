## InputPriceAtom
일단 InputPriceAtom을 구현하는 과정이 굉장히 힘들었다.

원래의도는 input창 내부에 가격을 입력하면 3자리씩 ,가 찍혀서 입력되도록 하고 싶었다.

하지만, price 값은 number타입이고 input은 text타입으로 해야 ,가 찍히는 형태로 구현할 수 있었다.

이 과정에서 

```jsx
<InputPriceAtom
            register={{ ...register('price', { valueAsNumber: true }) }}
            value={watch('price') || 0}
            placeholder="단가를 입력하세요."
          />
```

`valueAsNumber`를 통해 input에 찍힌 '1,345'형태의 string값을 ,를 빼는 과정을 거쳐 number로 변환해 useForm의 필드에 저장시키는 식으로 구현했다.

이 과정에서 

```jsx
   <input
        type="text"
        inputMode="numeric"
        className="w-full text-lg bg-bgColor p-3 rounded-xl font-BMJUA outline-none text-right"
        placeholder={placeholder}
        value={value.toLocaleString()}
        onChange={handleChangePrice}
        onFocus={moveToCursorAtTheEnd}
        {...rest}
      />
```

`value={value.toLocaleString()}`을 통해 input에 출력되는 값은 ,가 붙은 형태로 출력하고 싶었는데, value에 입력된 값이 `valueAsNumber`를 통하면서 ,가 들어간 string값이라 number로 변환하지 못하고 NaN을 뱉었고 이로 인해 ,가 붙은 inputValue가 0으로 초기화되는 이슈가 있었다.

이를 해결하기 위해선 input ref에 접근해서 innerText를 강제로 바꿔줘야 할거 같은데, 일단 HTMLInputElement의 ref.current는 readOnly이기 때문에 실패했다.

이 이슈때문에 하루가 소요되었지만 뚜렷한 해결책을 찾지 못했다.

그래서 일단 inputPriceAtom에는 toLocaleString을 적용시키지 않고, 데모버전을 구현하기로 결정했고 추후 이 부분을 개선할 예정이다.