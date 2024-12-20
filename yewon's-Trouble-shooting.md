## 🚪 Troubleshooting: Select Box 외부 클릭 시 옵션 닫기 문제

### 문제 설명
QuizLanding 컴포넌트에서 커스텀 Select Box를 구현하면서 발생한 주요 문제는 다음과 같습니다:

- Select Box 옵션이 열려 있는 상태에서 외부를 클릭했을 때, 옵션이 닫히도록 기능을 구현해야 했습니다.
- Select 컴포넌트가 커스텀 컴포넌트이기 때문에 부모 컴포넌트에서 각 Select Box DOM 요소를 참조하기 어려웠습니다.

### 요구사항
- 부모인 QuizLanding 컴포넌트가 각 Select 컴포넌트의 DOM 요소를 관리하고, 외부 클릭 이벤트를 감지해 Select 옵션을 닫아야 했습니다.
- 이를 위해 forwardRef를 사용해 부모에서 자식 DOM에 접근 가능하도록 해야 했습니다.

### 해결 과정

1. **forwardRef 사용으로 DOM 참조 전달**:
   - React의 forwardRef를 사용해 부모 컴포넌트에서 전달된 ref를 Select 컴포넌트 내부의 DOM 요소에 연결했습니다.
   - 이를 통해 부모 컴포넌트가 각 Select Box의 DOM을 제어할 수 있었습니다.
     ```javascript
     const Select = forwardRef(({ options, ...props }, ref) => {
       return (
         <SelectBoxWrap ref={ref}>
           {/* Select 컴포넌트 내용 */}
         </SelectBoxWrap>
       );
     });
     ```

2. **ref 배열로 다중 Select 관리**:
   - `useRef`와 `useEffect`를 활용해 Select Box 컴포넌트의 DOM 요소를 배열로 관리했습니다.
   - 배열에 저장된 ref를 기준으로 외부 클릭 여부를 판단하고 Select Box 옵션을 닫았습니다.
     ```javascript
     const selectRefs = useRef([]);
     useEffect(() => {
       const handleClickOutside = (event) => {
         if (
           selectRefs.current.every(
             (ref) => ref && !ref.contains(event.target)
           )
         ) {
           setOpenSelectIndex(null); // 모든 Select 옵션 닫기
         }
       };
       document.addEventListener("mousedown", handleClickOutside);
       return () => document.removeEventListener("mousedown", handleClickOutside);
     }, []);
     ```

3. **부모에서 자식으로 ref 전달**:
   - 부모에서 각 Select 컴포넌트로 ref를 전달해 DOM을 연결했습니다.
     ```javascript
     <Select
       ref={(el) => (selectRefs.current[0] = el)}
       index={0}
       options={categoryEntries}
       onSelectOption={selectCategory}
       isOpen={openSelectIndex === 0}
       onSelectOpen={handleSelectOpen}
     />
     ```

### 문제사항 결과 개선 🛠️
- Select Box 외부 클릭 시 옵션을 닫는 기능이 정상적으로 작동합니다.
- forwardRef를 활용해 부모에서 자식 DOM을 효율적으로 관리할 수 있었습니다.
- 구현한 로직은 Select Box가 다수일 때도 확장 가능하게 설계되었습니다.

### 배운 점
- React의 forwardRef를 사용해 커스텀 컴포넌트와 부모 간의 DOM 제어를 구현하는 방법을 학습했습니다.
- 외부 클릭 이벤트를 처리하는 패턴과 다중 DOM 참조 관리의 중요성을 이해했습니다.
