
import * as d3 from "d3";
- 해당 라이브러리를 필요한 페이지에서만 사용하는 경우 

window.d3 = d3;
- commonJS
- 프로젝트 전역으로 사용하고싶을경우,,, 

window.d3 = require("d3")
- commonJS  
- npm 설치 안할 경우 사용 불가 


* * *