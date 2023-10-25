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

1. NSSM 다운로드
2. 위치 이동
3. 실행 명령어
4. 확인
