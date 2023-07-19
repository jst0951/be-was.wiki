## 소켓 통신시, 서버의 포트는 새로 할당되는가?
https://docs.likejazz.com/time-wait/

위 내용을 보면, 적어도 리눅스에서는 socket을 파일로 관리하며, 서버가 active-close를 한다고 해도 서버가 바인딩되어 있는 포트(8080)가 다음 TCP 통신에 사용이 불가능해지진 않는 것을 알 수 있다.
즉 다음의 단계를 따른다.
1. 서버는 미리 운영체제에 특정 포트에 bind를 요청하고, 해당 포트가 사용 가능한 경우 ServerSocket을 생성한다.
2. Client가 서버에 요청하기 위해 os에 요청하여 socket을 생성, 이 때 os의 커널은 동적 포트 범위(https://forward-movement.tistory.com/188) 내에서 유효 포트를 제공한다.
3. 서버는 요청이 들어올 때까지 대기하고, Client의 요청이 들어오면 3 way handshake 후에 accept하게 된다. 이 때 연결 정보를 저장하는 ClientSocket이 생성되게 된다. 이 ClientSocket에는 요청한 client의 ip/port 정보, 서버의 ip/port정보(이는 ServerSocket의 값을 받는다.)를 포함한다.
4. 데이터 교환이 일어난다.
이후, 해당 통신이 닫힐 때에는 어느 쪽에서 닫는지에 따라 경우가 나뉜다.
### 클라이언트측에서 active close 하는 경우
1. 4 way handshake 후 클라이언트가 time_wait 상태가 된다.
2. 클라이언트는 time_wait 상태이므로 2MSL(해당 값은 운영체제 커널에 하드코딩되어 있어 운영체제에 따라 다르다.) 대기 후에 기존에 사용했던 포트를 이용할 수 있다.
### 서버측에서 active close 하는 경우
1. 4 way handshake 후 서버 소켓이 time_wait 상태가 된다.
2. 해당 소켓은 time_wait 상태가 되지만, 새로운 요청이 들어오면 새로운 소켓이 생성되어 요청을 처리한다.(이 때 서버를 다시 시작하려 하면 bind 단계에서 진행이 불가하다. 서버를 재시작하기 위해선 서버 포트를 사용했던 모든 소켓이 time_wait 상태를 벗어나야 가능하다.)

즉 서버의 동시 처리 능력은 프로세스별 최대 스레드 개수/최대 file descriptor(Socket Descriptor도 파일로 취급되어 같은 테이블을 공유한다.) 개수에 의존한다.
## 그렇다면 해당 파라미터들은 어디에 존재하는가?
https://techblog.woowahan.com/2569/

운영체제의 제약으로 존재하며, 각 프로세스 단위로 제약이 걸린다. 

제약에는 soft limit/hard limit 두 종류가 존재한다. Soft limit은 사용자 프로세스가 기본적으로 갖는 제약이며, hard limit까지 최대로 풀릴 수 있다.

위 본문의 내용을 참고하면, 기본적으로 soft limit까지 소켓(파일)을 열 수 있고, JDK의 경우 동작 옵션에 의해 limit을 hard limit까지 자동으로 증가시킨다.