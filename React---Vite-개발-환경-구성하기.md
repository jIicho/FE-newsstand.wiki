# React, Vite 개발 환경 설정하기   

1. Node.js 설치 확인 
2. React + Vite 프로젝트 생성하기       
         [ 터미널에서 ]
         - `npm create vite@latest my-react-app --template react` 작성 후 Enter  
              &rarr; "my-react-app 이라는 폴더에 Vite 기반의 React 프로젝트를 생성하겠다" 라는 뜻
         - 또는 `npm create vite@latest . --template react` 작성 후 Enter   
              &rarr; ".(현재 폴더)에 Vite 기반의 React 프로젝트를 생성하겠다" 라는 뜻
3. 의존성 설치  
         - `npm install` 후 Enter. 

   - 여기서 [ **의존성** ] 이란?  
  **의존성(Dependencies)**은 프로젝트가 정상적으로 작동하기 위해 필요한 외부 라이브러리나 패키지를 의미  
    예 )  React나 ESLint 같은 패키지들

   - 의존성을 설치하는 과정은 바로 프로젝트에서 필요한 라이브러리나 패키지를 다운로드해서 프로젝트에 추가하는 과정

4. Vite 개발 서버 실행 
         - `npm run dev` 후 Enter 
5. 터미널에 나타난 주소를 브라우저에서 열어보기   
         - React + Vite 기본 화면이 뜨면 성공!!!