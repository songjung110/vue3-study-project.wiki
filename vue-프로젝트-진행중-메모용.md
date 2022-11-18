
import * as d3 from "d3";
- 해당 라이브러리를 필요한 페이지에서만 사용하는 경우 

window.d3 = d3;
- commonJS
- 프로젝트 전역으로 사용하고싶을경우,,, 

window.d3 = require("d3")
- commonJS  
- npm 설치 안할 경우 사용 불가 


* * *


페이지 구조 (컨벤션)에 대한 고민
- 공통 컴포넌트 
> 재사용성이 다분할 경우 
- 페이지 컴포넌트(섹션 컨텐츠)
> 'view's / 'pageName' -- pageVue.Vue / 'content' -- content명Vue 파일 
'' 는 폴더 
