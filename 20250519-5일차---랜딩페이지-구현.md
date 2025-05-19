### 섹션 구분
* 랜딩페이지를 섹션별로 나눠 컴포넌트 화
* 랜딩페이지에서 각 섹션 설명칸을 공통 컴포넌트로 만들어 관리
(특정 페이지에서 사용되는 재사용 컴포넌트이기 때문에 "컴포넌트"로 분류하는게 적절하다고 판단)
  * 재사용 컴포넌트의 props로
```jsx
{
  title: string;
  subTitle: string;
  src: string;
  description: string;
  active?: boolean;
}
```
![image](https://github.com/user-attachments/assets/1438e02f-7829-4033-8b6c-adfbb068288f)

- 랜딩페이지에 들어가는 섹션이 추가되어도 컴포넌트를 다시 만드는 것이 아닌, 재사용 할 수 있도록 설계
- 그리고 아직 개발중인 섹션일 때를 고려하여 active가 false일 경우, 해당 섹션 영역에 "준비중 입니다" 문구 표시

### Framer motion 적용
정보 흐름을 사용자에게 명확하게 전달하기 위해 Framer motion을 적용.
```jsx
<motion.p
          viewport={{ amount: 0.1 }}
          initial={{ opacity: 0, y: 50 }}
          whileInView={{ opacity: 1, y: 0 }}
          transition={{
            duration: 0.5,
            y: { type: 'spring' },
          }}
          className="text-lg"
        >
          {subTitle}
        </motion.p>
        {/* title */}
        <motion.div
          viewport={{ amount: 0.1 }}
          initial={{ opacity: 0, y: 50 }}
          whileInView={{ opacity: 1, y: 0 }}
          transition={{
            delay: 0.2,
            duration: 0.5,
            y: { type: 'spring' },
          }}
          className="relative px-1 flex justify-center items-center"
        >
```
다만, 현재 같은 속성이 여러 요소에 적용되어 있어 이부분을 간소화 시키거나 컴포넌트화 시킬 방법이 없는지는 계속 생각할 필요 있음