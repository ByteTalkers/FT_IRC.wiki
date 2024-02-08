### socket
```cpp
#include <sys/types.h>
#include <sys/socket.h>
int socket<int domain, int type, int protocol);
```
소켓을 생성합니다.
**domain**은 소켓이 사용할 프로토콜 체계를 지정
**type**은 소켓의 타입 지정
**protocol**은 특정 프로토콜 지정합니다.
👉 성공 시 소켓 파일 디스크립터를 반환하고, 실패 시 -1
### setsockopt
```cpp
#include <sys/socket.h>
int setsockopt(int sockfd, int level, int optname, const void *optval, socklen_t  optlen);
```
소켓의 옵션을 설정합니다.
**sockfd**는 옵션을 설정할 소켓의 파일 디스크립터
**level**은 옵션의 레벨
**optname**은 설정할 옵셥의 이름
**optval**은 옵션의 값을 가리키는 포인터
**optlen**은 optval의 크기
👉 성공 시 0, 실패 시 -1
### getsockname
```cpp
#include <sys/socket.h>
int getsockname(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
```
소켓의 로컬 주소를 가져옵니다.
**sockfd**는 주소를 가져올 소켓의 파일 디스크립터
**addr**는 주소 정보를 저장할 구조체의 포인터
**addrlen**은 **addr**의 크기를 가리키는 포인터입니다.
👉 성공 시 0을, 실패 시 -1을 반환합니다.
### getprotobyname
```cpp
#include <netdb.h>
struct protoent *getprotobyname(const char *name);
```
프로토콜 이름으로 프로토콜 번호를 조회합니다.
**name**은 프로토콜의 이름입니다.
👉 성공 시 프로토콜 엔트리를 가리키는 포인터를 반환하고, 실패 시 NULL을 반환합니다.
### gethostbyname
```cpp
#include <netdb.h>
struct hostent *gethostbyname(const char *name);
```
호스트 이름으로 호스트 정보를 조회합니다.
**name**은 호스트의 이름입니다.
👉 성공 시 호스트 엔트리를 가리키는 포인터를 반환하고, 실패 시 NULL을 반환합니다.
### getaddrinfo
```cpp
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>
int getaddrinfo(const char *node, const char *service, const struct addrinfo *hints, struct addrinfo **res);
```
노드와 서비스의 이름을 이용해 주소 정보를 가져옵니다.
**node**는 호스트 이름 또는 주소
**service**는 서비스 이름 또는 포트 번호
**hints**는 조회를 위한 옵션을 지정하는 구조체
**res**는 결과 리스트의 헤드를 가리키는 포인터의 주소입니다
👉 성공 시 0을, 실패 시 비0 값을 반환합니다.
### freeaddrinfo
```cpp
#include <netdb.h>
void freeaddrinfo(struct addrinfo *res);
```
`getaddrinfo` 함수에 의해 할당된 메모리를 해제합니다
👉 **res**는 해제할 주소 정보 리스트의 헤드입니다.
### bind
```cpp
#include <sys/socket.h>
int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
```
소켓에 로컬 주소를 할당합니다.
**sockfd**는 소켓의 파일 디스크립터
**addr**는 할당할 주소 정보를 담고 있는 구조체의 포인터
**addrlen**은 **addr**의 크기입니다.
👉 성공 시 0을, 실패 시 -1을 반환합니다.
### connect
```cpp
#include <sys/socket.h>
int connect(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
```
소켓을 특정 주소에 연결합니다
**sockfd**는 연결할 소켓의 파일 디스크립터
**addr**는 연결할 주소 정보를 담고 있는 구조체의 포인터
**addrlen**은 **addr**의 크기입니다.
👉 성공 시 0을, 실패 시 -1을 반환합니다.
### listen
```cpp
#include <sys/socket.h>
int listen(int sockfd, int backlog);
```
소켓을 수신 상태로 전환하고, 동시에 접속할 수 있는 클라이언트의 최대 수를 지정합니다.
**sockfd**는 대기 상태로 만들 소켓의 파일 디스크립터,
**backlog**는 연결 대기열의 최대 길이입니다.
### accept
```cpp
#include <sys/socket.h>
int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
```
연결 요청을 수락합니다.
**sockfd**는 연결 요청을 대기 중인 소켓의 파일 디스크립터
**addr**는 연결한 클라이언트의 주소 정보를 저장할 구조체의 포인터
**addrlen**은 **addr**의 크기를 가리키는 포인터입니다.
👉 성공 시 새로운 소켓 파일 디스크립터를 반환하고, 실패 시 -1을 반환합니다.
### htons
```cpp
#include <netinet/in.h>
uint16_t htons(uint16_t hostshort);
```
16비트 호스트 바이트 순서의 숫자를 네트워크 바이트 순서로 변환합니다.
**hostshort**는 변환할 숫자입니다.
### htonl
```cpp
#include <netinet/in.h>
uint32_t htonl(uint32_t hostlong);
```
32비트 호스트 바이트 순서의 숫자를 네트워크 바이트 순서로 변환합니다.
**hostlong**는 변환할 숫자입니다.
### ntohs
```cpp
#include <netinet/in.h>
uint16_t ntohs(uint16_t netshort);
```
16비트 네트워크 바이트 순서의 숫자를 호스트 바이트 순서로 변환합니다.
**netshort**는 변환할 숫자입니다.
### ntohl
```cpp
#include <netinet/in.h>
uint32_t ntohl(uint32_t netlong);
```
32비트 네트워크 바이트 순서의 숫자를 호스트 바이트 순서로 변환합니다. 
**netlong**는 변환할 숫자입니다.
### inet_addr
```cpp
#include <arpa/inet.h>
in_addr_t inet_addr(const char *cp);
```
IPv4 주소 문자열을 네트워크 바이트 순서의 바이너리 주소로 변환합니다. 
**cp**는 변환할 IPv4 주소 문자열입니다.
### inet_ntoa
```cpp
#include <arpa/inet.h>
char *inet_ntoa(struct in_addr in);
```
네트워크 바이트 순서의 바이너리 IPv4 주소를 점 표기법 문자열로 변환합니다.
**in**는 변환할 IPv4 주소입니다.
### send
```cpp
#include <sys/socket.h>
ssize_t send(int sockfd, const void *buf, size_t len, int flags);
```
소켓을 통해 데이터를 전송합니다.
**sockfd**는 데이터를 전송할 소켓의 파일 디스크립터, 
**buf**는 전송할 데이터를 담고 있는 버퍼,
**len**는 버퍼의 크기, 
**flags**는 전송 옵션입니다.
👉 성공 시 전송된 바이트 수를 반환하고, 실패 시 -1을 반환합니다.
### recv
```cpp
#include <sys/socket.h>
ssize_t recv(int sockfd, void *buf, size_t len, int flags);
```
소켓을 통해 데이터를 수신합니다
**sockfd**는 데이터를 수신할 소켓의 파일 디스크립터
**buf**는 수신한 데이터를 저장할 버퍼
**len**는 버퍼의 크기,
**flags**는 수신 옵션입니다.
👉 성공 시 수신된 바이트 수를 반환하고, 실패 시 -1을 반환합니다.
### signal
```cpp
#include <signal.h>
sighandler_t signal(int signum, sighandler_t handler);
```
시그널 처리기를 설정합니다.
**signum**는 처리할 시그널 번호,
**handler**는 시그널을 처리할 함수입니다
👉 성공 시 이전에 설정된 처리기를 반환하고, 실패 시 SIG_ERR을 반환합니다.
### sigaction
```cpp
#include <signal.h>
int sigaction(int signum, const struct sigaction *act, struct sigaction *oldact);
```
시그널 처리 방식을 자세히 설정합니다.
**signum**는 설정할 시그널 번호,
**act**는 새로운 시그널 처리 방식을 지정하는 구조체의 포인터
**oldact**는 이전 시그널 처리 방식을 저장할 구조체의 포인터입니다
👉 성공 시 0을, 실패 시 -1을 반환합니다.
### lseek
```cpp
#include <sys/types.h>
#include <unistd.h>
off_t lseek(int fd, off_t offset, int whence);
```
열린 파일의 읽기/쓰기 위치를 변경합니다.
**fd**는 파일 디스크립터,
**offset**는 이동할 위치
**whence**는 이동의 기준입니다.
👉 성공 시 새로운 위치를, 실패 시 -1을 반환합니다.
### fstat
```cpp
#include <sys/stat.h>
int fstat(int fd, struct stat *buf);
```
열린 파일의 상태 정보를 조회합니다.
**fd**는 파일 디스크립터,
**buf**는 상태 정보를 저장할 구조체입니다.
👉 성공 시 0을, 실패 시 -1을 반환합니다.
### fcntl
```cpp
#include <fcntl.h>
int fcntl(int fd, int cmd, ... /* arg */ );
```
파일 디스크립터에 대한 다양한 명령을 실행합니다
**fd**는 파일 디스크립터,
**cmd**는 실행할 명령입니다.
👉 성공 시 명령에 따라 다르며, 실패 시 -1을 반환합니다.

### select
```cpp
#include <sys/select.h>
int select(int nfds, fd_set *readfds, fd_set *writefds, fd_set *exceptfds, struct timeval *timeout);
```
하나 이상의 파일 디스크립터 집합에 대해 읽기, 쓰기, 예외 상황을 감시합니다.
**nfds**는 감시할 파일 디스크립터의 최대값+1,
**readfds**, **writefds**, **exceptfds**는 각각 읽기, 쓰기, 예외를 감시할 파일 디스크립터 집합,
**timeout**은 대기할 최대 시간입니다.
👉 성공 시 변화가 감지된 파일 디스크립터의 수를, 실패 시 -1을 반환합니다.