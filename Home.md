
<br>
<br>
❤️ 뭉치자 프로젝트에 오신 것을 환영합니다 🤗
<br>
<br>
# 👪 뭉치자 프로젝트의 구성원

| [빈운기(T)](https://github.com/goorm12)                                                                  | [황혜인](https://github.com/hwanghaein)                                                                | [심동섭](https://github.com/ShimDongseup)                                                                | [김보영](https://github.com/BoYoung00)                                                                   |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| ![빈운기의 프로필 사진](https://github.com/user-attachments/assets/efd1f3b5-4112-4f7d-bc81-783a3bef1940) | ![황혜인 프로필 사진](https://github.com/user-attachments/assets/7fd7aca2-edb7-44af-b783-138d9a447236) | ![심동섭의 프로필 사진](https://github.com/user-attachments/assets/25adaf75-9eec-43a3-a167-6696b1bd45ca) | ![김보영의 프로필 사진](https://github.com/user-attachments/assets/ee5640bb-20e3-48c9-af77-f93b4161b7ed) |

<br>

# 👊 프로젝트 목표

> ❗ <strong>팀목표: 완성도있는 서비스를 완성하여 사용자들이 약속을 잡고 관리할때 우리가 만든 서비스를 실제로 사용하게끔 하는것이고 프로젝트 기간동안 다툼없이 잘 마무리 하는 것입니다.</strong>


<br>

# 💬 컨벤션

### 📌 커밋 컨벤션
<ul>
<li><code>feat</code> : 새로운 기능 추가</li>
<li><code>fix</code> : 버그 수정</li>
<li><code>test</code> : 테스트 코드 작성 및 수정</li>
<li><code>style</code> : 컴포넌트 스타일 및 테마 변경 등의 수정 사항</li>
<li><code>chore</code> : 화면 및 로직의 변화가 없는 작업(ex: 파일 구조 변경, 리팩토링)</li>
<li><code>setting</code> : Eslint, dependency, config 파일 등의 수정 사항 </li>
<li><code>docs</code> : README 파일 수정</li>
</ul>
<br>

### 네이밍 컨벤션
    
    직관적으로 의미를 파악할 수 있도록 가급적이면 약어를 사용하지 않습니다.
    
    ```jsx
    // bad
    const cArchitecture
    
    // good
    const cleanArchitecture 
    
    ```
    
    변수명은 카멜케이스
    
    ```jsx
    const menuPrice = 1000; ?
    ```
    
    폴더명는 소문자 파일명은 함수명이랑 동일(파스칼 케이스) - AppRouter 방식은 폴더명으로 url이 결정되니 소문자로 >> login/page.tsx         폴더명 + Page     
    
    apponitment-detail/page.tsx >> const AppointmentDetailPage
    
    고용 component들은 components 폴더 안에 page안에 component는 myPage → mypage관련 component
    
    `폴더명`
    
    - ex) components, domain/entities
    
    `파일명`
    
    - components/Button.tsx, domain/entities → User.ts
    
    `상수` 는 스네이크 케이스를 활용해 대문자와 _ 를 사용해 선언합니다.
    
    ```jsx
    const THIS_IS_CONSTANT = 'string';
    ```
    
### React and Typescript
    
    `함수` 
    
    const 화살표 함수 사용
    
    ```jsx
    const Home = () => {
    	return <div>Home Page</div>
    }
    
    export default Home;
    ```
    
    `props` 로 전달되는 핸들러 함수는 on 으로 시작합니다.
    
    ```jsx
    interface Props {
      onClick: (event) => void;
    }
    
    const Component = (onClick: Props) => {
      return <></>;
    }
    ```
    
    컴포넌트 내부에서 직접 정의하는 이벤트 핸들러 함수는 `handle` 로 시작합니다.
    
    ```jsx
    const Component = (props) => {
      const handleClick = (event) => console.log(event);
    
      return <></>;
    }
    ```
    
    `children` 을 `props` 로 포함 할 경우 `React.ReactNode` 로 타이핑 합니다.
    
    ```tsx
    type Props = {
      children: React.ReactNode;
    }
    
    const Component = (props: Props) => {
      return <div>{props.children}</div>;
    }
    ```
    
    정말 타입이 난해하지 않는 경우를 제외하고는 `any` 를 사용하지 않습니다.
    
### Function
    - 함수가 어떤 기능을 하는 함수인지 함수명을 보고 알 수 있도록 선언합니다.
    - Typescript 를 활용해 리턴 타입과 매개 변수를 정확하게 타이핑 해줍니다.
    - 이벤트를 핸들링 하는 함수는 handle 접두사를 이용합니다.
    - 함수는 const 화살표 함수 사용
### 변수 선언 키워드
    - var 키워드를 사용하지 않고 const 와 let 을 사용하여 변수를 선언합니다.
### 전역변수
    - 네임스페이스를 사용하여 전역변수를 최소화하며 암묵적인 전역변수는 절대로 사용하지 않습니다.

# 📆 데일리 스크럼
MoongChiJa 프로젝트는 2025년 1월 16일 ~ 2025년 2월 13일까지의 기간 동안 진행되었습니다.

#### 📅 프로젝트 1주차 (01월 16일 ~ 01월 23일)

| 일       | 월  | 화  | 수         | 목  | 금  | 토  |
|----------|-----|-----|------------|-----|-----|-----|
|          |     |     | 1      | 2   | 3   | 4   |
| 5        | 6   | 7   | 8          | 9   | 10  | 11  |
| 12       | 13  | 14  | 15         | [16](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250116(%EB%AA%A9)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | [17](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250117(%EA%B8%88)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | 18  |
| 19       | [20](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250120(%EC%9B%94)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | [21](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250121(%ED%99%94)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | [22](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250122(%EC%88%98)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)         | [23](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/moongchija/wiki/20250123(%EB%AA%A9)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | 24  | 25  |
| 26       | 27 | 28 | 29    | 30 | 31  |     |

#### 📅 프로젝트 2주차 (01월 24일 ~ 01월 31일)

| 일       | 월  | 화  | 수         | 목  | 금  | 토  |
|----------|-----|-----|------------|-----|-----|-----|
|          |     |     | 1      | 2   | 3   | 4   |
| 5        | 6   | 7   | 8          | 9   | 10  | 11  |
| 12       | 13  | 14  | 15         | 16  | 17  | 18  |
| 19       | 20  | 21  | 22         | 23  | 24  | 25  |
| 26       | 27 | 28 | 29    | 30 | 31  |     |

#### 📅 프로젝트 3주차 (02월 01일 ~ 02월 08일)
| 일  | 월  | 화  | 수  | 목  | 금  | 토        |
|-----|-----|-----|-----|-----|-----|-----------|
|          |      |      |      |      |      | 1    |
| 2        | 3    | 4    | 5    | 6    | 7    | 8         |
| 9        | 10   | 11   | 12   | 13   | 14   | 15        |
| 16       | 17   | 18   | 19   | 20   | 21   | 22        |
| 23       | 24   | 25   | 26   | 27   | 28   | 29        |

#### 📅 프로젝트 4주차 (02월 09일 ~ 02월 13일)
| 일  | 월  | 화  | 수  | 목  | 금  | 토        |
|-----|-----|-----|-----|-----|-----|-----------|
|          |      |      |      |      |      | 1    |
| 2        | 3    | 4    | 5    | 6    | 7    | 8         |
| 9        | 10   | 11   | 12   | 13   | 14   | 15        |
| 16       | 17   | 18   | 19   | 20   | 21   | 22        |
| 23       | 24   | 25   | 26   | 27   | 28   | 29        |



# 💡 주간 스프린트 회의
|week1|week2|week3|week4|
|---|---|---|---|
|[01월 16일 - 01월 23일]|[01월 24일 - 1월 31일]|[02월 01일 - 02월 08일]|[02월 09일 - 02월 13일]
