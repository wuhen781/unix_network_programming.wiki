Welcome to the unix_network_programming wiki!

![image](https://user-images.githubusercontent.com/22366410/189521265-1f453822-da0f-4c54-a0aa-f7f71eb93724.png)

int socket(int domain, int type, int protocol);
domain
AF_LOCAL //本地通信
AF_INET //IPv4
AF_INET6 //IPv6
type
SOCK_STREAM //TCP
SOCK_DGRAM //UDP
SOCK_RAW //Provides raw network protocol access.
protocol
0 //SOCK_STREAM，SOCK_DGRAM

int connect(int sockfd, const struct sockaddr *servaddr, socklen_taddrlen);
sockfd //return from socket function

int bind (int sockfd, const struct sockaddr *myaddr, socklen_taddrlen);
sockfd //return from socket function

int listen (int sockfd, int backlog);
sockfd //return from socket function
backlog //limit the number of outstanding connections in the socket's listen queue