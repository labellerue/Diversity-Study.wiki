: 사용자 간섭 없이 특정한 기능을 수행하는 실행 파일.<br>
: 윈도우 운영 체제가 시동될 때 백그라운드 모드에서 실행됨.

## 서비스 관리자 열기
1. 윈도우 검색창에 '서비스' 검색
2. 실행 앱에 'services.msc' 검색

## 서비스 등록 내장 명령어 
> // 서비스 시작<br>
> net startservice
>
> // 서비스 중지<br>
> net stopservice "서비스명"
>
> // 서비스 일시 중지<br>
> net pauseservice "서비스명"
>
> // 서비스 다시 시작<br>
> net continueservice "서비스명"
>
> // 서비스 비활성화<br>
> sc config "서비스명" start=disabled

## NSSM
: Non Sucking Service Manager<br>
: 실행중인 서비스를 모니터링하고 중지되면 다시 시작함.

### 서비스 등록 방법
> 1. NSSM 다운로드 : http://nssm.cc/download
> 2. NSSM 설치 위치 : C:\Program Files
> 3. CMD에서 NSSM 실행파일 위치로 이동.
> 4. CMD에서 NSSM 실행 명령어 입력 : nssm.exe install <서비스명>
> 5. UI창에 정보 입력<br>
> Path : 실행파일 위치<br>
> Startup directory : 서비스할 프로젝트 경로<br>
> Argument : node가 실행할 파일<br>
> Service name : 등록할 서비스명<br>
> 예시 ) nodejs 웹 애플리케이션 배포<br>
> ![nssm](https://github.com/labellerue/Diversity-Study/assets/43876995/b84a05a3-8ecf-4f11-938a-fcfeb3bd9fe5)
> 6. Install service 실행
> 7. 서비스가 등록되었는지 서비스 앱에서 확인

### 명령어
> // 서비스 등록<br>
> nssm.exe install<서비스명><br>
> nssm install \<servicename> \<program> \[\<arguments>]
>
> // 서비스 시작<br>
> nssm start <servicename>
>
> // 서비스 중지<br>
> nssm stop <servicename>
>
> // 서비스명 수정<br>
> nssm.exe edit<서비스명>
>
> // 서비스 상태 확인<br>
> nssm status <servicename>
>
> // 서비스 삭제<br>
> nssm.exe remove <서비스명>

### NSSM을 사용하는 이유
- 일반 프로그램이나 배치 파일도 서비스에 등록할 수 있도록 역할을 대신하고 중개해주기 때문.
- 윈도우 서비스는 서비스 인터페이스에 대응해 빌드된 응용프로그램을 등록해야 서비스 상에서 제대로 동작.