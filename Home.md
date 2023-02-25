Welcome to the apt wiki!
# 网络编程基础

## 必备指令

```shell
# 找网址的端口信息和IP信息
ping [ip address] [-c ping的次数(默认无限)] [-i ping的间隔(单位s,默认1s)]

# 当前进程间关系
pstree





```







## 一、网络通信的读与写

网络中的文件也是要通过读和写两个操作来完成传递的，服务端将要发送的文件写入socket流中，客户端再从socket流中读取出服务端传入的文件，完成所谓的网络通信。  
要认识所谓网络中的socket，我们要先学会本地的“socket”，也就是一般的读写文件，下面我就从Linux的读写文件开始，以技入道。

### Linux文件的读与写

首先，想要读写文件，需要一点依赖，如下：  
**#include<sys/types.h>**  
**#include<sys/stat.h>**   
**#include<fcntl.h>** 文件控制  
**#include<unistd.h>** 文件写入、关闭需要  

常用API：  
int open(const char *path,int flag);  
打开文件path，成功返回文件描述符，若失败则返回-1   
flag:  
O_CREAT  没文件就创建文件  
O_TRUNC  删除全部现有的数据  
O_APPEND  尾加  
O_RDONLY  只读打开  
O_WRONLY  只写打开  
O_RDWR  读写打开  

ssize_t write(int fs,const void *buf,size_t bnytes);  
成功返回写入的字节数，否则返回-1  
ssize_t read(int fs,void *buf,size_t );  
成功返回接收到的字节数，否则返回-1  

### 网络上的读与写

socket的含义和上面接近，只是发生在网络之间  
socket(int domain,int type, int protocol);  
成功则返回问价描述符，否则返回-1  
domain：协议族（protocol family) 常见的有：  
PF_INET:IPv4  
PF_INET6:IPv6  
type：套接字类型，常见的有：  
SOCK_STREAM：面向连接的套接字  
SOCK_DGRAM：面向消息的套接字  
套接字类型的区别主要有三个方面：  
1.消息完整性；  
2.边界性；  
3.顺序性；  

## 二、IP地址、端口以及数据

### IP地址

主要分为两类：
1.网络IP地址  
2.主机IP地址  

#### 网络IP

网络IP地址主要用来区分网络，可以把多个主机连接起来    
IPv4地址族有A,B,C,D,E五类，E一般不会使用，其都是4字节IP地址  

#### 地址IP

地址IP用以确定接接收信息的主机，此外，因为主机可以同时利用网络做多种不同的事情，于是其接收不同信息时通常也会使用不同的socket，于是操作系统会分配每个socket到不同的port以传输不同类型的信息。    
值得注意，同类socket（例如TCP socket）不能复用一个端口，而不同类socket（例如TCP和UDP）可以复用一个端口  

只需通过IP地址的首字节就可以判断出地址的类别：
A类首地址：0～127 二进制00000000～011111111  
B类首地址：128～191 二进制 10000000～10111111
C类首地址：192～223 二进制 11000000～11010000
第一位是0则是A类，前两位10是B类，前两位是11是C类，便于快速找到主机

网络地址和地址ip的差异：
地址ip可以分配给主机，而网络地址不能分配给主机
网络地址等于地址ip与网络子掩码的与

### IPv4地址结构体

```cpp
struct sockaddr_in
{
  sa_family_t sin_family;  //地址族
  uint16_t sin_port;    //16位TCP/UDP端口号
  struct in_addr sin_addr;  //32位IP地址
  char sin_zero[8];    //不使用
}
struct in_addr
{
  In_addr_t s_addr;    //32位IPv4地址
}
struct sockaddr  
{
  sa_family_t sin_family;
  char sa_data[14];
}

//一些初始化的操作：
// IP地址初始化
in_addr_t inet_addr(char * addr); //将IP地址字符串转为4byte数据
int inet_aton(char * addr,struct in_addr * sin_addr);//1表示传递成功，0表示失败
char* inet_ntoa(struct in_addr  adr); //将IP地址转为IP地址字符串
in_addr_t htonl(INADDR_ANY)//表示自动获取运行服务器端端计算机IP地址
int bind(sock,(sockaddr *)&ser_addr,sizeof(ser_addr))//将地址信息绑定到socket，-1为失败返回
int listen(int sock,int backlog)//使希望端套接字描述符进入监听状态，第二个参数是连接请求等待队列的长度，-1为失败返回
int accept(int sock,struct sockaddr* addr,socklen_t* addrlen)//成功创建返回套接字描述符，失败返回-1
//该函数会自动创建套接字，并连接到发起请求端客户端
int connect(int sock,struct sockaddr* servaddr,socklen_t addrlen)


//C语言基础知识
int fputs(const char* str,FILE* stream)//把字符串写入到指定的流stream中，但不包括空字符串。该函数返回一个非负值，错误返回EOF
//错误返回文件流：stderr，与fputs结合用来输出输出错误异常
//输出文件流： stdout，用来输出字符串
fputs(message,stderr);
fputc(‘\n’,stderr);//该函数将第一个参数的字符加到stderr文件流的最后一位
puts(char* str) //将字符串打印到显示屏上，只能打印字符串
fgets(char* str,int max_size,stdin) //输入文件流，用来输入
strcmp(char* a,char* b) //按字典序比较，相等则返回0，否则返回1 or -1

```



## 三、基于TCP的服务端/客户端

首先是简单的信息传输

```c++
//
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<unistd.h>
#include<arpa/inet.h>
#include<sys/socket.h>
void error_handling(char * message);

int main(int argc,char *argv[])
{
    int serv_sock;
    int clnt_sock;

    struct sockaddr_in serv_addr;
    struct sockaddr_in clnt_addr;
    socklen_t clnt_addr_size;

    char message[]="hello world!";
    
    if(argc!=2)
    {
        printf("Usage: %s <port>\n",argv[0]);
        exit(1);
    }

    serv_sock=socket(PF_INET,SOCK_STREAM,0);
    if(serv_sock==-1)
    {
        error_handling("socket() errot");
    }

    memset(&serv_addr,0,sizeof(serv_addr));
    serv_addr.sin_family=AF_INET;
    serv_addr.sin_addr.s_addr=htonl(INADDR_ANY);
    serv_addr.sin_port=htons(atoi(argv[1]));

    if(bind(serv_sock,(struct sockaddr*)&serv_addr,sizeof(serv_addr))==-21)
        error_handling("bind() error");

    if(listen(serv_sock,5)==-1)
        error_handling("listen() error");
    
    clnt_addr_size=sizeof(clnt_addr);
    clnt_sock=accept(serv_sock,(struct sockaddr*)&clnt_addr,&clnt_addr_size);
    if(clnt_sock==-1)
        error_handling("accept() errot");

    write(clnt_sock,message,sizeof(message));
    close(clnt_sock);
    close(serv_sock);
    return 0;
}
void error_handling(char *message)
{
    fputs(message,stderr);
    fputc('\n',stderr);
    exit(1);
}

//客户端
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<unistd.h>
#include<arpa/inet.h>
#include<sys/socket.h>
void error_handling(char * message);

int main(int argc,char *argv[])
{
    int sock;
    struct sockaddr_in serv_addr;
    char message[30];
    int str_len=0;
    int idx=0,read_len=0;

    if(argc!=3)
    {
        printf("Usage :%s <ip> <port> \n",argv[0]);
        exit(1);
    }
    sock=socket(PF_INET,SOCK_STREAM,0);
    if(sock==-1)error_handling("socket() error");

    memset(&serv_addr,0,sizeof(serv_addr));
    serv_addr.sin_family=AF_INET;
    serv_addr.sin_addr.s_addr=inet_addr(argv[1]);
    serv_addr.sin_port=htons(atoi(argv[2]));

    if(connect(sock,(struct sockaddr*)&serv_addr,sizeof(serv_addr))==-1)
    error_handling("connect() error!");

    str_len=read(sock,message,sizeof(message)-1);
    if(str_len==-1)
    error_handling("read error");


    // while(read_len=read(sock,&message[idx++],1))
    // {
    //     if(read_len=-1)
    //     error_handling("read() error!");

    //     str_len+=read_len;
    // }

    printf("Message from server : %s \n",message);
    close(sock);
    return 0;

}
void error_handling(char *message)
{
    fputs(message,stderr);
    fputc('\n',stderr);
    exit(1);
}
```



考虑一种特殊情况：数据传输时由于数据过长，没能一次性读完就显示了，此时需要进行完美数据传输，以下代码结合echo服务器进行了完美数据传输

```c++
//服务端
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<unistd.h>
#include<arpa/inet.h>
#include<sys/socket.h>
#define BUF_SIZE 1
void error_handling(char* message);

int main(int arg,char* argv[])
{
    int ser_sock,clnt_sock,str_len;
    char message[BUF_SIZE];
    struct sockaddr_in ser_addr;
    struct sockaddr_in clnt_addr;
    socklen_t clnt_len;

    ser_sock=socket(PF_INET,SOCK_STREAM,0);
    memset(&ser_addr,0,sizeof(ser_addr));

    ser_addr.sin_family=AF_INET;
    ser_addr.sin_addr.s_addr=htonl(INADDR_ANY);
    ser_addr.sin_port=htons(atoi(argv[1]));

    if(bind(ser_sock,(struct sockaddr*)&ser_addr,sizeof(ser_addr))==-1)
        error_handling("bind error!");
    if(listen(ser_sock,5)==-1)
        error_handling("listen error!");

    clnt_len=sizeof(clnt_addr);

    for(int i=1;i<=5;++i)
    {
        clnt_sock=accept(ser_sock,(struct sockaddr*)&clnt_addr,&clnt_len);
        if(clnt_sock==-1)
        error_handling("accept error!");
        else
        printf("client %d is connected successfully\n",i);

        while((str_len=read(clnt_sock,message,BUF_SIZE))!=0)
            write(clnt_sock,message,str_len);

        close(clnt_sock);
    }
    close(ser_sock);
    
    return 0;
}
void error_handling(char* message)
{
    fputs(message,stderr);
    fputc('\n',stderr);
    exit(1);
}


//客户端
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<unistd.h>
#include<arpa/inet.h>
#include<sys/socket.h>
#define BUF_SIZE 1024
void error_handling(char* message);

int main(int arg,char* argv[])
{
    int sock,str_len;
    char message[BUF_SIZE];
    struct sockaddr_in addr;
    sock=socket(PF_INET,SOCK_STREAM,0);
    memset(&addr,0,sizeof(addr));

    addr.sin_family=AF_INET;
    addr.sin_addr.s_addr=inet_addr(argv[1]);
    addr.sin_port=htons(atoi(argv[2]));

    if(connect(sock,(struct sockaddr*)&addr,sizeof(addr))==1)
        error_handling("connect error!");
    else 
        printf("connect................\n");

    while(1)
    {
        printf("please input echo info(q or Q to quit): ");
        fgets(message,BUF_SIZE,stdin);

        if( !strcmp(message,"q\n") || !strcmp(message,"Q\n") ) break;
        int rec_len=0,clnt_len;
        str_len=write(sock,message,strlen(message));
        read(sock,message,BUF_SIZE);
        // 以下内容实现了完美数据接收
        // while( rec_len<str_len )
        // {
        //     clnt_len=read(sock,message,BUF_SIZE);
        //     rec_len+=clnt_len;
        // }
        
        printf("receive info from server:%s",message);
    }
    close(sock);



    return 0;
}
void error_handling(char* message)
{
    fputs(message,stderr);
    fputc('\n',stderr);
    exit(1);
}
```



计算服务器

```c++
//服务端
#include<stdio.h>
#include<stdlib.h>
#include<ctype.h>
#include<string.h>
#include<unistd.h>
#include<arpa/inet.h>
#include<sys/socket.h>
#define BUF_SIZE 1024
#define RTL_SIZE 4
#define OPSZ 4
void error_handling(char* message);
int calculate(int op_cnt,int p[],char op);

int main(int arg,char* argv[])
{

    int ser_sock,clnt_sock;
    int str_len,result,op_cnt;
    char func[BUF_SIZE];
    struct sockaddr_in ser_addr;
    struct sockaddr_in clnt_addr;
    socklen_t clnt_len;

    ser_sock=socket(PF_INET,SOCK_STREAM,0);
    memset(&ser_addr,0,sizeof(ser_addr));
    ser_addr.sin_family=AF_INET;
    ser_addr.sin_addr.s_addr=htonl(INADDR_ANY);
    ser_addr.sin_port=htons(atoi(argv[1]));

    if(bind(ser_sock,(struct sockaddr*)&ser_addr,sizeof(ser_addr))==-1)
        error_handling("bind error!");

    if(listen(ser_sock,5)==-1)
        error_handling("listen error!");

    clnt_len=sizeof(clnt_addr);

    for(int i=0;i<5;++i)
    {
        op_cnt=0;
        clnt_sock=accept(ser_sock,(struct sockaddr*)&clnt_addr,&clnt_len);
        read(clnt_sock,&op_cnt,1);
        printf("op_cnd= %d\n",op_cnt);
        int rcv_len=0,clnt_len;
        while(rcv_len<=(op_cnt*OPSZ+2))
        {
            clnt_len=read(clnt_sock,&func[rcv_len],BUF_SIZE);
            rcv_len+=clnt_len;
        }
        result=calculate(op_cnt,(int*)func,func[rcv_len-1]);
        printf("calculate over %d!\n",result);
        write(clnt_sock,(char*)&result,sizeof(result));

        close(clnt_sock);
    }
    close(ser_sock);
    return 0;
}
void error_handling(char* message)
{
    fputs(message,stderr);
    fputc('\n',stderr);
    exit(1);
}
int calculate(int op_cnt,int p[],char op)
{
    printf("%c\n",op);
    int res=0;
    switch(op)
    {
        case '+':
        for(int i=0;i<op_cnt;++i) res+=p[i];
        break;

        case '-':
        res=p[0];
        for(int i=1;i<op_cnt;++i) res-=p[i];
        break;

        case '*':
        res=p[0];
        for(int i=1;i<op_cnt;++i) res*=p[i];
        break;

        case '/':
        res=p[0];
        for(int i=1;i<op_cnt;++i) res/=p[i];
        break;
    }
    return res;
}


//客户端
#include<stdio.h>
#include<stdlib.h>
#include<ctype.h>
#include<string.h>
#include<unistd.h>
#include<arpa/inet.h>
#include<sys/socket.h>
#define BUF_SIZE 1024
#define RTL_SIZE 4
#define OPSZ 4
void error_handling(char* message);

int main(int arg,char* argv[])
{
    int sock,op_cnt,result;
    char msg[BUF_SIZE]; 
    struct sockaddr_in addr;

    sock=socket(PF_INET,SOCK_STREAM,0);
    memset(&addr,0,sizeof(addr));
    addr.sin_family=AF_INET;
    addr.sin_addr.s_addr=inet_addr(argv[1]);
    addr.sin_port=htons(atoi(argv[2]));

    if(connect(sock,(struct sockaddr*)&addr,sizeof(addr))==-1)
        error_handling("connect error!");
    else
        printf("connect............\n");

        printf("please input operation count (q or Q to quit):");
        scanf("%d",&op_cnt);
        msg[0]=(char)op_cnt;
        printf("%d\n",op_cnt);
        //if( !strcmp(op_cnt,'q\n') || !strcmp(op_cnt,'Q\n')) break;
        for(int i=0;i<op_cnt;++i)
        {
            printf("please input num %d  :",i+1);
            scanf("%d",(int*)&msg[i*OPSZ+1]);
        }
        fgetc(stdin);
        printf("please input operation :");
        scanf("%c",&msg[op_cnt*OPSZ+1]);


        write(sock,msg,op_cnt*OPSZ+2);

        read(sock,&result,RTL_SIZE);
        printf("result is : %d\n",result);
    

    close(sock);
    return 0;
}

void error_handling(char* message)
{
    fputs(message,stderr);
    fputc('\n',stderr);
    exit(1);
}




```





## 四、基于UDP的服务端/客户端

UDP传输方式的优缺点(相较于TCP)：

1.可靠性弱(容易发生数据损毁)

2.速度快(没有类似于TCP种ACK那种应答消息)

与TCP传输的核心差别：==流控制机制==，TCP在不可靠的IP层进行流控制，但UDP缺少这种流控制机制

此外，TCP比UDP慢主要有两个原因：

1.TCP收发数据前后进行连接设置以及清除

2.收发数据过程中为保证可靠性而添加的流控制

![image-20221201222748129](C:\Users\28635\AppData\Roaming\Typora\typora-user-images\image-20221201222748129.png)



UDP的数据I/O函数

```c++
#include<sys/socket.h>

ssize_t sendto(int sock,void *buff,size_t nbytes,int flags,struct sockaddr *to,socklen_t addrlen);
//功能：填写地址并传输数据
//成功返回传输字节数，否则返回-1
// sock:	用于传输数据的UDP套接字描述符；
// buff:	保存待传输数据的缓冲地址值
// nbytes:	待传输的数据长度，以字节为单位
// flags:	可选项参数，若没有则传0
// to:		存有目标地址信息的sockaddr结构体变量的地址值
// addrlen:	传递给参数to的地址值结构体变量长度

ssize_t recvfrom(int sock,void *buff,size_t nbytes,int flags,struct sockaddr *from,socklen_t *addrlen)
//功能：填写地址并接收数据
//成功返回接收字节数，否则返回-1
// sock:	用于接收数据的UDP套接字描述符；
// buff:	保存待接收数据的缓冲地址值
// nbytes:	待接收的数据长度，以字节为单位
// flags:	可选项参数，若没有则传0
// from:	存有发送端地址信息的sockaddr结构体变量的地址值
// addrlen:	传递给参数from的地址值结构体变量长度
```

实现一个基于UDP的echo服务器

```c++
// server
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<unistd.h>
#include<arpa/inet.h>
#include<sys/socket.h>

#define BUF_SIZE 30
void error_handling(char *str);

int main(int argc,char* argv[])
{
    int serv_sock;
    char message[BUF_SIZE];
    int str_len;
    socklen_t addrlen;
    struct sockaddr_in serv_adr,clnt_adr;
    if( argc!=2) 
    error_handling("please input correct para!");

    serv_sock=socket(PF_INET,SOCK_DGRAM,0);
    if(serv_sock==-1) 
    error_handling("serv_sock failed!");

    memset(&serv_adr,0,sizeof(serv_adr));
    serv_adr.sin_family=AF_INET;
    serv_adr.sin_addr.s_addr=htonl(INADDR_ANY);
    serv_adr.sin_port=htons(atoi(argv[1]));

    if(bind(serv_sock,(struct sockaddr*)&serv_adr,sizeof(serv_adr))==-1)
    error_handling("bind() error !");

    while(1)
    {
        addrlen=sizeof(clnt_adr);
        str_len=recvfrom(serv_sock,message,BUF_SIZE,0,(struct sockaddr*)&clnt_adr,&addrlen);
        sendto(serv_sock,message,str_len,0,(struct sockaddr*)&clnt_adr,addrlen);
    }
    close(serv_sock);
    return 0;
}

void error_handling(char* str)
{
    fputs(str,stderr);
    fputc('\n',stderr);
    exit(1);
}

// client
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<unistd.h>
#include<arpa/inet.h>
#include<sys/socket.h>

#define BUF_SIZE 30
void error_handling(char* message);

int main(int arg,char* argv[])
{
    int sock,str_len;
    char message[BUF_SIZE];
    socklen_t socklen;
    struct sockaddr_in addr,ser_adr;

    sock=socket(PF_INET,SOCK_DGRAM,0);
    memset(&addr,0,sizeof(ser_adr));
    ser_adr.sin_family=AF_INET;
    ser_adr.sin_addr.s_addr=inet_addr(argv[1]);
    ser_adr.sin_port=htons(atoi(argv[2]));

    while(1)
    {
        printf("insert message(q to quit): ");
        fgets(message,sizeof(message),stdin);

        if( !strcmp(message,"q\n") || !strcmp(message,"Q\n") ) break;

        sendto(sock,message,strlen(message),0,(struct sockaddr*)&ser_adr,sizeof(ser_adr));
        socklen=sizeof(ser_adr);
        str_len=recvfrom(sock,message,strlen(message),0,(struct sockaddr*)&ser_adr,&socklen);
        message[str_len]=0;
        printf("Message from server: %s\n",message);
    }
    close(sock);
    return 0;
}

void error_handling(char* message)
{
    fputs(message,stderr);
    fputc('\n',stderr);
    exit(1);
}
```

### UDP套接字的特点

最主要特点：UDP套接字有边界性，写几次数据就要读几次。

### 已连接套接字和未连接套接字

由于默认用法就是未连接套接字，这里解释一下已连接套接字，收件解释一下已连接套接字和未连接套接字的差别：

未连接套接字由于每次都要变更目标地址，因此发多少次数据就要用多少个sendto，这相当影响效率，因此有了已连接套接字，这样可以节省许多注册目标IP和port信息的时间，提高了效率

```c++
// 以下为创建已连接套接字的一般流程
sock = socket(PF_INET,SOCK_DGRAM,0);
memset(&adr,0,sizeof(adr));
adr.sin_family=AF_INT;
adr.sin_addr.s_addr=...
adr.sin_port=...
connect(sock,(struct sockaddr*)&adr,sizeof(adr));
```



$Question:$

$1.UDP为什么比TCP速度快？为什么TCP数据传输可靠而UDP不可靠?$

$2.UDP数据报项对方主机的UDP套接字传输过程中，IP和UDP分别负责哪些部分？$

$3.UDP一般比TCP快，但根据交换数据的特点，其差异为动态的，分析何种情况UDP性能优于TCP？$

$4.客户端TCP套接字调用connect函数会自动分配IP和端口号，UDP不调用bind函数，如何恰当地分配IP以及端口号？$

$5.TCP客户端必须调用connec函数，而UDP可以选择性调用，分析下UDP调用connect有哪些优势？$

$6.小练习：编写服务器端和客户端，使之轮流收发信息$





> 精准，而优雅

## 五、优雅地断开套接字连接

$之前的套接字关闭是调用close(socket)进行单方面的关闭，这样关闭会带来一系列问题：$

$执行close的socket完全关闭，无法进行数据的收发，如此一来，在其关闭前必须收到的数据就会在传输途中销毁$

$如此说来，我们想要完美的控制数据的流通以及套接字的关闭，就需要同时控制传输流和接收流，也就是Half-close$



### shutdown函数

$简单来说，就是只关闭一个流的操作$

```c++
#include<sys/socket.h>

int shutdown(int sock,int howto);
// 成功则返回0，失败返回-1
// sock	需要断开的socket文件描述符
// howto 传递断开方式信息：传输(SHUT_WR) or 接收(SHUT_RD) OR 同时断开I/O(SHUT_RDWR)
// 注意：SHUT_WR执行后，如果输出缓冲中还有未传输的数据，则会将数据传输至目标主机
```

$下面基于shutdown来实现一个CS结构的端口$

```c++
// 服务端
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<unistd.h>
#include<arpa/inet.h>
#include<sys/socket.h>

#define BUF_SIZE 30
void error_handling(char* message);

int main(int argc,char* argv[])
{
    int ser_sd,clnt_sd;
    FILE * fp;
    char buf[BUF_SIZE];
    int read_cnt;
    struct sockaddr_in serv_adr,clnt_adr;
    socklen_t clnt_size;

    fp=fopen("server.c","rb");
    ser_sd=socket(PF_INET,SOCK_STREAM,0);
    memset(&serv_adr,0,sizeof(serv_adr));
    serv_adr.sin_family=AF_INET;
    serv_adr.sin_addr.s_addr=htonl(INADDR_ANY);
    serv_adr.sin_port=htons(atoi(argv[1]));

    if(bind(ser_sd,(struct sockaddr*)&serv_adr,sizeof(serv_adr))==-1)
        error_handling("fucking port error!");
    
    listen(ser_sd,5);

    clnt_size=sizeof(clnt_adr);
    clnt_sd=accept(ser_sd,(struct sockaddr*)&clnt_adr,&clnt_size);

    while(1)
    {
        read_cnt=fread((void*)buf,1,BUF_SIZE,fp);
        if(read_cnt<BUF_SIZE)
        {
            write(clnt_sd,buf,read_cnt);
            break;
        }
        write(clnt_sd,buf,BUF_SIZE);
    }
    shutdown(clnt_sd,SHUT_WR);
    read(clnt_sd,buf,BUF_SIZE);
    printf("Message from client: %s \n",buf);

    fclose(fp);
    close(clnt_sd);
    close(ser_sd);

    return 0;
}

void error_handling(char* message)
{
    fputs(message,stderr);
    fputc('\n',stderr);
    exit(0);
}

// 客户端
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<unistd.h>
#include<arpa/inet.h>
#include<sys/socket.h>

#define BUF_SIZE 30
void error_handling(char* message);
int  main(int argc,char* argv[])
{
    int sd;
    FILE* fp;

    char buf[BUF_SIZE];
    int read_cnt;
    struct sockaddr_in ser_adr;

    fp=fopen("receive.dat","wb");
    sd=socket(PF_INET,SOCK_STREAM,0);

    memset(&ser_adr,0,sizeof(ser_adr));
    ser_adr.sin_family=AF_INET;
    ser_adr.sin_addr.s_addr=inet_addr(argv[1]);
    ser_adr.sin_port=htons(atoi(argv[2]));

    connect(sd,(struct sockaddr*)&ser_adr,sizeof(ser_adr));

    while((read_cnt=read(sd,buf,BUF_SIZE))!=0 )
    fwrite((void*)buf,1,read_cnt,fp);

    puts("Received file data!");
    write(sd,"Thank you",10);
    fclose(fp);
    close(sd);

    return 0;
}
void error_handling(char* message)
{
    fputs(message,stderr);
    fputc('\n',stderr);
    exit(0);
}
```

$Question:$

$1.理解TCP中'流'的概念,判断UDP中能否形成'流'？$

$2.close(socket)会带来的问题$

$3.Half-close的理解$



## 六、域名以及网络地址

$DNS(Domain\ Name\ System,域名系统)是对IP地址和域名进行相互转换的系统，核心是DNS服务器$

$域名：容易记且易表述的IP地址$

$域名访问和IP地址访问的差别：$

$域名访问即输入网址，由DNS服务器负责将网址转换为IP地址；而IP地址访问则直接访问到该网站。简单来说，$

$域名就是IP地址的虚拟地址,需要将之转化未IP地址才能访问$

$经典指令：$

$ ping\quad url\quad:查看域名IP地址$

$nslookup \quad \ \ :进入ns检查，再输入server可以得到默认的DNS服务器地址$

### IP地址和域名之间的相互转换

$由于IP地址通常很容易发生变更，相对的，域名往往不那么容易变更，因此编写程序通常需要使用域名，此时，域名和$

$IP地址的转换就迫在眉睫$

```c++
// 利用域名获取IP地址
#include<netdb.h>
struct hostent * gethostbyname(const char* hostname);
// 成功返回hostent结构体指针，失败返回NULL指针
// 该函数只需要传递域名字符串，即可返回域名对应的IP地址，不过信息会装入hostent结构体返回，结构体定义如下
struct hostent
{
    char * h_name;	//offical name
    char ** h_aliases  //alias list
    int h_addrtype   //host address type
    int h_length	//address length ,ipv4 4字节，ipv6 16字节
    char ** h_addr_list   //address list
}
// 值得注意：为什么h_addr_list用的是char *而不是in_addr *？
// answer： 因为有可能是ipv4，但也有可能是ipv6,为了保持通用性，就用char*

// 简单例子 
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<unistd.h>
#include<arpa/inet.h>
#include<sys/socket.h>
#include<netdb.h>

int main(int argv,char * argc[])
{
    int i;
    struct hostent *host;

    host =gethostbyname(argc[1]);

    printf("Official name: %s \n",host->h_name);
    for(int i=0;host->h_aliases[i];++i)
        printf("Aliases %d :%s \n",i+1,host->h_aliases[i]);
    printf("Address type :%s \n",host->h_addrtype==AF_INET?"AF_INET":"AF_INET^");
    for(int i=0;host->h_addr_list[i];++i)
    printf("IP addr %d:%s \n",i+1,inet_ntoa(*(struct in_addr*)host->h_addr_list[i]));
    return 0;
}


// 利用IP地址获取域名
#include<netdb.h>
struct hostent * gethostbyaddr(const char* addr,socklen_t len,int family);
// 成功时返回hostent结构体变量地址值，失败则返回NULL指针
// addr : 含有IP地址信息
// len  : 地址信息的字节数
// family : 地址族信息

//简单例子
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<unistd.h>
#include<arpa/inet.h>
#include<sys/socket.h>
#include<netdb.h>

int main(int argc,char* argv[])
{
    int i;
    struct hostent *host;
    struct sockaddr_in addr;
    memset(&addr,0,sizeof(addr));
    addr.sin_addr.s_addr=inet_addr(argv[1]);
    host=gethostbyaddr((char*)&addr.sin_addr,4,AF_INET);
    printf("Official name: %s \n",host->h_name);
    for(i=0;host->h_aliases[i];++i)
     printf("Aliases %d : %s \n",i+1,host->h_aliases[i]);
    printf("Address type: %s \n",(host->h_addrtype==AF_INET)?"AF_INET":"AF_INET6");
    for(i=0;host->h_addr_list[i];++i)
     printf("IP addr %d :%s \n",i+1,inet_ntoa(*(struct in_addr*)host->h_addr_list[i]));

    return 0;
}
```





## 七、套接字的多种可选项

### 套接字可选项和I/O缓冲大小









# 多线程基础

## 1. 程序、进程以及线程

> 首先区分程序和进程。

$1.程序和进程最大的区别是：程序是固定的(静态的)存储在硬盘中，而进程则是动态的存在于内存中$

$2.一个程序可以有多个进程，但一个进程只能由一个程序$

$3.进程是操作系统进行资源分配的基本单位，进程拥有完整的虚拟空间$



### Linux下的进程

> 主要分为两部分：
>
> 1.进程的生与死(产生与终止)
>
> 2.进程间的交互(通信和同步)





### 2.进程和线程

> 最有意义的概念

需要由以下共识：

$1.进程是操作系统进行资源分配的基本单元，进程拥有完整的虚拟空间。除了CPU资源外，线程分配到的都是共享资源$

$2.线程是进程的一部分，若没有进行显式线程分配，则认为进程是单线程的；若在进程中创建了线程，则多线程$

$3.多线程和多进程相比，同质在于都是并行处理，差异在于进程可以轻易实现资源共享，而多进程则方法有限$

$4.进程有控制表PCB，系统通过PCB对进程进行调度，线程有线程控制表TCB，但TCB状态比PCB少很多$





### 3.具体API

> 首先要知道如何获取当前的进程id以及其父进程id

#### 进程号获取getpid() and getppid()

```c
#include<sys/types.h>
#include<unistd.h>
#include<stdio.h>

int main()
{
  pid_t pid,ppid;  // pid_t属于一个typedef类型定义为 unsigned int(4bytes)
  // getpid() : 获得当前进程的进程id
  // getppid() : 获得当前进程的父进程id
  pid=getpid();
  ppid=getppid();
  return 0;
}
```

#### 进程复制fork()

```c
#include<sys/types.h>
#include<unistd.h>

pid_t fork(void); // fork函数原型，成功时返回进程id，否则为返回-1，其作用是以当前进程为蓝本复制一个新的进程，其id和当前进程id不同
// fork函数会返回两个值，第一个值返回在父进程中，数值为产生的子进程的pid，另一个值返回在子进程中，数值为0
// 因为如上所述，产生子进程的时候其实是复制父进程的内容，也就是说子进程中也会走下面的三个判断语句

int main()
{
    pid_t pid;
    pid=fork();
    if( pid==-1 ){
        printf("线程创建失败！\n");
        return -1;
    }
    else if( pid==0 ){
        printf("现在进入的是子进程，现在的pid值为:%d,当前的进程id是：%d，当前进程的父进程id为:%d \n",pid,getpid(),getppid());
        return 0;
    }
    else{
        printf("现在进入的是父进程，现在的pid值为:%d,当前的进程id是：%d \n",pid,getpid());
        return 0;
    }
    return 0;
}
// 代码解析：
// 首先在10行进行了fork，这意味着此时分出两个进程：1.父进程，拿到子进程pid后进第三个条件；2.子进程，拿到0后进第二个条件。最后分别打印出代码中的内容：
现在进入的是父进程，现在的pid值为:564,当前的进程id是：563 
现在进入的是子进程，现在的pid值为:0,当前的进程id是：564，当前进程的父进程id为:563 
```



#### system()方式

> 阻塞当前进程直到指定的指令执行完毕

```c++
#include<stdlib.h>
int system(const char * command);
// 执行该函数时，会调用fork()、execve()、waitpid()，只要失败一个，system()就调用失败
// 返回值
// -1 : 失败
// 127 : sh不能执行时
// 当前进程状态值 : 成功
```





#### exec族()函数

> exec()函数创建一个新进程，系统会用新进程代替原有进程，且新进程的pid和旧进程的pid一致

```c++
#include<unistd.h>
extern char **environ;
int execl(const char* path,const char* arg,...);
int execlp(const char* file,const char* arg,...);
int execle(const char* path,const char* arg,...,char* const envp[]);
int execv(const char* path,char* const argv[]);
int execvp(const char* file,char* const argv[]);

// 注意 : 其中只有execve()时真正意义上的系统调用，其他5个函数都是在此基础上经过包装的函数
// 此类函数调用成功不会返回(因为与原进程完全同质),如果失败则会返回-1

```





## 2.进程间通信和同步

> Linux下的多个进程间的通信机制叫做IPC，在Linux下有多种进程间通信的方法：半双工通道、FIFO(命名管道)、消息队列、信号量、共享内存等



### 2.1 半双工通道

> 管道是一种将两个进程之间的标准输入输出链接起来的机制。源自UNIX

##### 2.1.1 基础概念

> 所谓半双工，就是一个进程的输出端和另一个进程的输入端相连接的单项通信方法，在shell中用 | 来i表示

```shell
# 例如以下指令
ll | grep *.c
# 本质上来说，管道(pipeline)创建于进程，每次创建两个文件描述符来操作管道，一个读一个写
# 例如进程A给进程B发送数据，先用写，将A中数据写入pipe，然后读入进程B
```



##### 2.2.2 pipe()函数

```c++
#include<unistd.h>
int pipe(int filedes[2]);
// filedes[2]是文件描述符的数组，用以表述两个文件描述符，其中的第一个元素(下标0)是为了读操作而创建和打开的，第二个元素是为了写操作而创建和打开的、
// easy to say，fd[1]的输出是fd[0]的输入
// 函数执行成功返回0，否则返回-1

// pipe函数实现进程间读写样例

#include<stdio.h>
#include<sys/types.h>
#include<unistd.h>
#include<stdlib.h>
#include<string.h>

int main()
{
  char data[]="hello pipeline!";
  char buf[1024];
  int nbytes;
  int p_id;
  int res;
  
  int fd[2];
  int* read_=&fd[0];
  int* write_=&fd[1];
  
  res=pipe(fd);
  if( res==-1 ){
    printf("管道创建失败!\n");
    return -1;
  }
  
  p_id=fork();
  if( p_id==-1 ){
    printf("进程创建失败!\n");
    return -1;
  }
  else if( p_id==0 ){
    close(*read_);
    res=write(*write_,data,strlen(data));
    return 0;
  }
  else{
    close(*write_);
    nbytes=read(*read_,buf,1024);
    printf("子进程的id为:%d,父进程收到的消息为:%s,父进程收到的数据长度为:%d \n",p_id,buf,nbytes);
  }
  return 0;

}


```

> 此外，管道操作具有阻塞性
>
> 原子性：要么完整执行，要么不执行

```c++
// 以子进程向父进程传输数据为例
// 若子进程调用write向pipe中写入数据，此时只有当缓冲区内容完全写入pipe且父进程完全读取了(没有数据可读)pipe中的数据后，write函数才会返回值(退出)

#define K 1024
#define SIZE (128*K)

int main()
{
  char data[SIZE]="hello pipeline!";
  char buf[10*K];
  int nbytes;
  int p_id;
  int res;
  
  int fd[2];
  int* read_=&fd[0];
  int* write_=&fd[1];
  
  res=pipe(fd);
  if( res==-1 ){
    printf("管道创建失败!\n");
    return -1;
  }
  
  p_id=fork();
  if( p_id==-1 ){
    printf("进程创建失败!\n");
    return -1;
  }
  else if( p_id==0 ){

    int WS=SIZE;
    close(*read_);
    
    while(WS>=0){

    res=write(*write_,data,WS);
    if( res>0 ){
        WS-=res;
        printf("子进程写入管道的数据量为%d,剩余数据%d\n",res,WS);
    }
    else{
        sleep(10);
    }
    }
    return 0;
  }
  else{
    close(*write_);

    while(1){
        nbytes=read(*read_,buf,sizeof(buf));

        if(nbytes<=0){
            printf("没有数据可以读取了!\n");
        }
        printf("父进程接收到数据量为%d,内容为%s\n",nbytes,buf);
    }
    
  }
  return 0;

}
```



##### 2.2.3 命名管道

> 在文件系统中，命名管道是以设备特殊文件的形式存在的
>
> 不同的进程可以通过命名管道共享数据

```C++
#include<sys/types.h>
#include<sys/stat.h>
int mkfifo(const char* pathname,mode_t mode);
// 默认的，命名管道FIFO总是处于阻塞态，也就是如果设置了读权限，
```





##### 2.3.4 消息队列

> 消息队列是内核地址空间中的内部链表，通过Linux内核在各个进程之间传递内容

```c++
// 1. 消息缓冲区结构 struct msgbuf
// 该结构是常用的结构，程序员可以依此为模板来定义自己的消息结构
#include<linux/msg.h>
struct msgbuf{
  long mtype; // 消息类型。由用户给某个消息设定一个类型，可以在消息队列中正确地发送和接收自己的消息；例如服务端可以接收多个客户端的连接，服务端为每个客户端设定一个消息类型，信息传递按照消息类型在服务端和客户端之间传递，同时消息类型还能区分不同的客户端
  char mtext[1]; // 消息数据。这个数据可以是灵活的，可以是自己设定的struct,关键是希望传递的信息
};
// 上面的消息数据 char mtext[1]; 我们可以自定义为以下：
struct msgmbuf{
  long mtype;
  char mtext[10];
  long length;
};
// 虽说与 自定义 的 消息数据 给定的模板不同，但 消息类型 是一致的，消息通过内核在进程间进行收发时，内核不对 消息数据 进行转换，因此任何消息都可以发送，但是发送的消息大小是有限制的，在Linux/msg.h中的定义如下
#define MSGMAX 8192
// 消息总的大小(消息类型+消息数据)不能超过8kB(k=1024,B=byte=8bit,b=bit),mtype是long类型，4B

// 2. 消息队列内部数据结构 msgid_ds
struct msgid_ds{
  struct ipc_perm msg_perm;		// 消息队列的许可权限信息以及创建者信息等
  time_t msg_stime;	// 发送到队列的最后一个消息的时间戳
  time_t msg_rtime;	// 接收到队列的最后一个消息的时间戳
  time_t msg_ctime;	// 对队列进行最后一次变动的时间戳
  unsigned long __msg_cbytes;	// 在队列驻留的总字节数
  msgqnum_t msg_qnum;	// 当前处于队列中的消息数目
  msglen_t msg_qbytes;	// 队列中能容纳的字节的最大数目
  pid_t msg_lspid;	// 发送最后一个消息进程的pid
  pid_t msg_lrpid;	// 接收最后一个消息进程的pid
};
struct ipc_perm{
  key_t key;	// 函数msgget()使用的键值
  uid_t uid;	// 用户的uid
  gid_t gid;	// 用户组的gid
  uid_t cuid; // 创建者uid
  gid_t cgid;	// 创建者的gid
  unsigned short mode;	// 权限 eg:0777
  unsigned short seq;		// 序列号
};

// 3. 键值构建ftok()函数
#include<sys/types.h>
#include<sys/ipc.h>
key_t ftok(const char* pathname,int proj_id);
// 作用：将路径名和项目的标识符转变为一个系统V的IPC键值
// 简单来说，IPC通信需要ID号，而这个ID号由ftok函数生成
// eg:
key_t key;
char* msgpath="ipc/msg";
key=ftok(msgpath,'a');
// 如此一来，key就生成好了(key值的生成基于文件)


// 4. 获得消息msgget()函数
// 创建一个新的消息队列，或者访问一个现有的队列，可以使用该函数，原型如下
#include<sys/types.h>
#include<sys/ipc.h>
#include<sys/msg.h>
int msgget(key_t key,int msgflg);
// 先用key来和内核中其他消息队列现有的关键字值比较，比较之后打开或者访问操作依赖于msgflg参数的内容
// msgflg:
// IPC_CREAT : 如果在内核中不存在该队列，则创建它
// 若只使用该关键字，则msgget()返回新创建消息队列的消息队列标识符 或者 返回现有的具有同一关键字值的队列的标识符(简单来说，没有则创建一个并返回标识符，否则直接返回已有的标识符)
// IPC_EXCL : 当与IPC_CREAT一起使用时，如果队列早已存在则将出错；该语句的作用在于：保证没有一个现存的队列为了访问而被打开
// eg:
key_t key;	
int msg_flags,msg_id; // 创建消息标志和消息标识符
msg_flags=IPC_CREAT|IPC_EXCL;	// 消息的标志为建立、可执行
msg_id=msgget(key,msg_flags|0x0666);	// 建立消息
if( -1==msg_id ){
  printf("消息建立失败!\n");
  return 0;
}

// 5.发送消息msgsnd()函数
// 一旦获得了队列标识符，用户就可以在该消息队列上执行相关的操作了
#include<sys/types.h>
#include<sys/ipc.h>
#include<sys/msg.h>
int magsnd(int msgid,const void* msgp,size_t msgsz,int msgflg);

// msgid : 队列标识符，也就是msgget()创建消息后的返回值
// msgp	 : 指向一个消息缓冲区
// msgsz : 包含着消息的大小，单位是byte，这个大小不包括消息类型(4bytes)
// msgflg : 可以设置为0(表示忽略)表示调用进程将被阻塞直到可以写为止；也可以设置为IPC_NOWAIT(非阻塞)

*********************************************************
* void *memcpy(void *destin, void *source, unsigned n); *// 将source的内容拷贝到destin中
*********************************************************
 
// 6.接收消息msgrcv()函数
// 获得队列标识符后，用户就可以开始在消息队列上执行消息队列的接收操作
#include<sys/types.h>
#include<sys/ipc.h>
#include<sys/msg.h>
ssize_t msgrcv(int msgid,void* msgp,size_t msgsz,long msgtype,int msgflg);

// msgid : 指定队列
// msgp : 缓冲区变量地址，获取的消息存放在这
// msgsz : 缓冲区大小
// msgtype : 从队列中获取指定的消息类型，如果mtype是0，则返回对了列中最老的信息，不管该消息类型是什么
// msgflg : 默认为阻塞；IPC_NOWAIT的话，如果队列中没有消息，那么该次调用进程会返回ENOMSG；客户端在等待消息时队列被删除，那么会返回EIDRM；如果在进程阻塞并等待消息的到来时捕获量了一个信号，那么会返回EINTR


// 7. 消息控制msgctl()函数
#include<sys/types.h>
#include<sys/ipc.h>
#include<sys/msg.h>
int msgctl(int msgid,int cmd,struct msgid_ds* buf);
// msgclt()向内核发送一个cmd命令，内核根据此来判断进行何种操作;
// buf为应用层和内核空间进行数据交换的指针
// cmd : 可以为：
// IPC_STAT : 获取队列的msqid_ds结构，并把它存放在buf变量指定的地址中，通过此方法可以使应用层获得当前消息队列的设置情况，比如是否有消息到来等
// IPC_SET : 设置队列的msqid_ds结构的ipc_perm成员值，它是从buf中取得该值的；简单来说就是让应用层可以修改消息队列的权限
// IPC_RMID : 内核删除队列；顾名思义，内核会吧此消息队列从系统中删除


// 消息队列繁琐异常，需要一个例子清醒以下头脑：
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<sys/types.h>
#include<unistd.h>
#include<time.h>
#include<sys/ipc.h>
#include<sys/msg.h>

void msg_show_attr(int msg_id,struct msqid_ds msg_info)
{
    int ret=-1; // 返回值
    sleep(1);
    ret=msgctl(msg_id,IPC_STAT,&msg_info);
    if( ret==-1){
        printf("获取消息失败！\n");
        return ;
    }
    printf("\n");
    printf("当前队列中的字节数为: %ld\n",msg_info.msg_cbytes);

    printf("当前队列中的消息数: %d\n",(int)msg_info.msg_qnum);

    printf("当前队列中的最大字节数: %d\n",(int)msg_info.msg_qbytes);

    printf("最后发送消息的进程: %d\n",msg_info.msg_lspid);

    printf("最后接收消息的进程: %d\n",msg_info.msg_lrpid);

    printf("最后发送消息的时间: %s\n",ctime(&(msg_info.msg_stime)));

    printf("最后接收消息的时间: %s\n",ctime(&(msg_info.msg_rtime)));

    printf("最后变化的时间: %s\n",ctime(&(msg_info.msg_ctime)));

    printf("消息UID是: %d\n",msg_info.msg_perm.uid);

    printf("消息GID是: %d\n",msg_info.msg_perm.gid);
}

int main(void)
{
    int ret=-1;
    int msg_flags,msg_id;
    struct msgmbuf{
        long	mtype; 		// 这里值得注意：若把mtype设为int型，则之后发送消息会失败
        char mtext[100];
    };
    struct msqid_ds msg_info;
    struct msgmbuf msg_mbuf;

    int msg_sflags,msg_rflags;
    // 消息队列创建begin
    char *path=".";
    ret=ftok(path,'c');
    if( ret==-1 ){
        printf("键值创建失败!\n");
        return -1;
    }
    printf("键值生成为:%d\n",ret);
    msg_id=msgget(ret,msg_flags|0x0666);
    if( msg_id==-1 ){
        printf("消息队列创建失败!\n");
        return -1;
    }
    msg_show_attr(msg_id,msg_info);
    // 消息队列创建end

    // 消息队列发送消息begin
    msg_sflags=IPC_NOWAIT;
    msg_mbuf.mtype=10;
    memcpy(msg_mbuf.mtext,"测试消息",sizeof("测试消息"));

    ret=msgsnd(msg_id,&msg_mbuf,sizeof("测试消息"),msg_sflags);
    printf("测试消息发送返回值%d \n",ret);
    if( ret==-1 ){
        printf("测试消息发送失败!\n");
    }
    msg_show_attr(msg_id,msg_info);
    // 消息队列发送消息end

    // 消息队列接收消息begin
    msg_rflags=IPC_NOWAIT|MSG_NOERROR;
    ret=msgrcv(msg_id,&msg_mbuf,100,10,msg_rflags);
    if( ret==-1 ){
        printf("接收消息失败!\n");
    }
    else{
        printf("接收消息成功，长度为: %d \n",ret);
    }
    msg_show_attr(msg_id,msg_info);
    // 消息队列接收消息end

    ret=msgctl(msg_id,IPC_RMID,NULL);
    if( ret==-1 ){
        printf("消息队列删除失败!\n");
        return 0;
    }
    return 0;
}
```

##### 2.3.5 信号量

> 信号量是一种计数器，用以控制对多个进程共享的资源所进行的访问；通常有锁机制来保证一个进程访问特定资源时别的进程无法访问

```c++
// 1. 信号量数据结构
union semun{
  int val;		// 整型变量
  struct semid_ds* buf;	// semid_ds结构指针
  unsigned short* array;	// 数组类型
  struct seminfo* __buf; 	// 信号量内部结构
}

// 2. 新建信号量函数semget()
#include<sys/types.h>
#include<sys/ipc.h>
#include<sys/sem.h>
int semget(key_t key,int nsems,int semflg);
// 用于创建一个新的信号量集合，或者访问现有的集合
// key : 是ftok生成的键值
// nsems : 指定在新的集合中应该创建的信号量的数目
// semflsg : 打开信号量的方式,常见的方式如下
// IPC_CREAT : 如果内核中不存在这样的信号量集合，则把它创建出来
// IPC_EXCL : 当与IPC_CREAT一起使用时，如果信号量已经存在，那么操作将失败、

// 利用semget()函数包装建立信号量的代码如下
typedef int sem_t;
union semun{
  int val;
  struct semid_ds* buf;
  unsigned short* array;
} arg;
sem_t CreateSem(key_t key,int value)
{
	union semun sem;
  sem_t semid;
  sem.val=value;
  
  semid=semget(key,0,IPC_CREATE|0666);
  if(-1==semid)
  {
    printf("create semaphore error\n");
    return -1;
  }
  semctl(semid,0,SETVAL,sem);
  return semid;
}

// 3.信号量操作函数semop()
#include<sys/types.h>
#include<sys/ipc.h>
#include<sys/sem.h>
int semop(int semid,struct sembuf* sops,unsigned nsops);
// 信号量的 P、V操作 (注释在下方) 是向已创建好的信号量发送命令完成的，semop用以发送命令
// sops : 指向将要在信号量集合上进行操作的数组，sops指向的类型是sembuf
// nsops : sops数组中操作的个数
// 信号量操作的标志
struct sembuf{
  ushort sem_num;	// 信号量的编号
  short sem_op;		// 信号量的操作(正负或者是0)
  short sem_flg;	// 信号量的操作标识
};
// 增加信号量函数
int sem_p(sem_t semid)
{
  struct sembuf sops={0,+1,IPC_NOWAIT};
  return (semop(semid,&sops,1));
}
int sem_v(sem_t semid)
{
  struct sembuf sops={0,-1,IPC_NOWAIT};
  return semop(semid,&sops,1);
}

// 4.控制信号量参数semctl()函数
#include<sys/types.h>
#include<sys/ipc.h>
#include<sys/sem.h>
int semctl(int semid,int semnum,int cmd,...);
// 和ioctl函数类似，信号量的其它操作是通过函数semctl()来完成
// semnum : 是将要执行操作的信号量的编号，它是信号量集合的一个索引值
// cmd : 通常有以下操作:
// IPC_STAT : 获取某个集合的semid_ds结构，并把它储存在semun联合体的buf参数所指定的地址中
// IPC_SET : 设置某个集合的semid_ds结构的ipc_perm成员的值
// IPC_RMID : 从内核删除该集合
// GETALL : 用于获取集合中所有信号量的值。该信号量的值存放于semun中的array中
// GETNCNT : 返回当前正在等待资源的进程的数目
// GETPID : 返回最后一次执行semop调用的进程的PID
// GETVAL : 返回集合中某个信号量的值
// SETVAL : 把集合中单个信号量的值设置为联合体的val成员的值
// SETALL : 把集合中所有信号量的值设为semun的array成员所包含的对应值
// val : 当执行SETVAL时，它用于指定要把信号量设置成什么值
// buf : 在执行IPC_STAT/IPC_SET中使用，代表内核中所使用的内部信号量数据结构的一个复制
// array : 使用GETALL/SETALL命令中的一个指针，在设置或者获取集合中所有信号量的值的过程中，将会用到该数组
// 


```

>PV操作是一种实现进程互斥与同步的有效方法。PV操作与信号量的处理相关，P表示通过的意思，V表示释放的意思。

> PV操作是典型的同步机制之一。用一个信号量与一个消息联系起来，当信号量的值为0时，表示期望的消息尚未产生；当信号量的值非0时，表示期望的消息已经存在。用PV操作实现进程同步时，调用P操作测试消息是否到达，调用V操作发送消息。





##### 2.3.6 共享内存

> 多个进程之间共享一块物理内存，但地址不同，只需要将某段内存段中的内容进行映射即可完成进程间通信，这时IPC最快捷的方式，因为没有中间件

```c++
// 1.创建共享内存函数shmget()
#include<sys/ipc.h>
#include<sys/shm.h>
int shmget(key_t key,size_t size,int shmflg);
// key是IPC键值，将与其他共享内存键值比较，比较后的操作则都依赖于shmflg参数的内容
// shmflg : 常用参数如下
// IPC_CREAT : 如果内核中不存在该内存段，则创建之
// IPC_EXCL : 与CREAT一起使用时，如果内存段已经存在，则此次调用将失败

// 2.获得共享内存地址函数shmat()
#include<sys/types.h>
#include<sys/shm.h>
void* shmat(int shmid,const void* shmaddr,int shmflg);
int shmdt(const void* shmaddr);

```

