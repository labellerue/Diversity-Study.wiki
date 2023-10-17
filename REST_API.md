: Representational State Transfer<br>
: 자원을 이름으로 구분하여 해당 자원의 상태를 주고 받는 모든 것을 의미.

## [특징]
> * JSON 혹은 XML를 통해 데이터를 주고 받는 것이 일반적
> * 웹의 기존 기술과 HTTP 프로토콜을 그대로 활용하기 때문에 웹의 장점을 최대한 활용할 수 있는 아키텍처 스타일
> * 기능 설명
>     - HTTP URI(Uniform Resource Identifier)를 통해 자원(Resource)을 명시하고, HTTP Method(POST, GET, PUT, DELETE)를 통해 해당 자원에 대한 CRUD Operation을 적용하는 것을 의미
>     - CRUD Operation
>     - Create : 생성(POST)
>     - Read : 조회(GET)
>     - Update : 수정(PUT)
>     - Delete : 삭제(DELETE)
>     - HEAD: header 정보 조회(HEAD)
> * 단점 : 표준이 없음
>     - 사용할 수 있는 메소드가 4가지 밖에 없음
>     - 구형 브라우저가 지원해주지 못하는 부분이 있음 -> put, delete 사용 못함, pushState 지원하지 않음.

참고 : https://gmlwjd9405.github.io/2018/09/21/rest-and-restful.html