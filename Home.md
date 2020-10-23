### Write 함수 구현
"github.com/mvo5/libsmbclient-go" 패키지에는 samba로부터 file read하는 것만 있고 write 하는 것이 구현되어 있지 않은 상태였다.  
그런데 samba write가 필요한 관계로, fork 한 후 write만 추가로 구현하였다.  
사용법은 기존 Read() 함수와 유사하게 Write() 함수를 호출하면 된다.
