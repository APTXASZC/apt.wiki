# C++妙用

>

## 字符串

```c++
// to_string(T t)
// 将数值类型转换为为字符串类型，T可以是int,double,float等



```



# 数学符号

## 1.取整

$取整符号包含两种：向上或向下取整:$

$向下取整:\ 小于等于当前值的最大整数，记为[n]，例如[\frac{10}{3}]=3，[\frac{9}{3}]=3$

$向上取整:\ 大于等于当前值的最小整数，\begin{cases} n,\ n\in Z \\ \\ [n]+1，\ n\notin Z \end{cases}$

$常用代码(API)：$

```c++
// 向下取整
int floor(T t)		// 向下取整函数
// 1.整数除法形式
cout<<5/2<<endl;	// 2
// 2.浮点数形式
cout<<floor(3.3)<<endl	// 3

// 向上取整
int ceil(T t)			// 向上取整函数
// 整数除法形式
cout<<(n+d-1)/n<<endl		// 本质上就是d/n的向上取整
// 浮点数形式
cout<<ceil(3.3)<<endl		// 4
// 注意点：ceil中如果用形如ceil(3/2)的形式会失效，因为3/2结果是int型的1，ceil后仍为1，实际上应该是2
// 所以用ceil时把内部转为浮点型即可	ceil((float)3/2)

// 四舍五入
int round(T t)
cout<<round(1.5)<<endl	// 2
cout<<round(1.49)<<endl // 1
// 注意：要慎用round，因为浮点型会有误差，导致结果有所偏差，例如1.5可能是1.4999999999导致结果偏差
```





# $头文件$

## $预防头文件重复包含$

$当我们在包含头文件时，有时很难避免重复包含头文件，因此我们需要用一些手法来避免这样的问题$

$头文件首位$

```c++
#ifndef _SOMEHEAD_H_		// 若未包含该头文件
#define _SOMEHEAD_H_		// 则定义(包含)该头文件
// snip								 // 文件内容
#endif								 // 结束
```

$若头文件被重复包含(两层以上)，则其内函数要内联inline$



# $流$

## $cin输入错误后的挽回$

> $有时使用cin时难免会有输入错误，且一旦错误后就会开始无限循环，因此需要解决该问题$

```c++
// 输入错误，如下例
int a;
while(true)	cin>>a;
// 此时如果我们输入abc之类的非int型内容，就会出错，且难以挽回，此时需要如下操作
while(true)
{
  if(cin>>a){ ... }
  else
  {
    cin.clear();		// 删除错误标志位	错误标志位可以通过 cin.rdstate()来读取
    							// rdstate: 	0:无错误		1:已达到文件尾 	2:非致命错误		3:致命错误
    cin.ignore(1024,'\n');	// 把cin缓冲区中换行符前的1024个字符剔除
  }
}
```



# $参数$

## $int \ main(int \  argc,char\ *argv[\ ])中参数的意义$

> 过去不太清楚其中的含义

```c++
// 首先 
// int argc 表示程序运行时的参数数量

// char * argv[]则储存程序运行时输入的参数

// 例如：
// 我们使用tcp网络时，一般会输入
// ./xxx.out 9190 
// 这里的./xxx.out就是第一个参数，也就是argv[0],之后的参数以此类推
// 此时的argc就是2，因为执行时我们输入了两个参数
```





# $C++基础$

> 包括里面的数据结构等内容

## 1.容器

> 分为Sequence Containers(顺序容器) 以及 Associative Containers(关联容器) 还有Unordered Containers(无序容器)











## 2.内存管理

> 学而不思则罔，思而不学则殆



### $1.四个层面的基本用法$

```c++
// 1. malloc and free						C函数
void* p1=malloc(512);		// 分配一个512bytes的空间
free(p1);			// 释放该空间

// 2. new and delete						C++表达式
complex<int>* p2=new complex<int>;	// new一种类型(该类型的大小已经确定)
delete p2;			// 释放

// 3. operator new()  /  operator delete()				C++函数
void* p3=::operator new(512);	// 源码中是调用的malloc
::operator delete(p3);	//	源码中调用的是free
// 该方法与方法1类似

// 4. allocator<T>::allocate() / allocator<T>::deallocate()			C++标准库
// 以下是三种编译器的差别
#ifdef _MSC_VER
// 函数均为 non-static
  int* p4=allocator<int>().allocate(3,(int*)0);	// 分配3个int
allocator<int>().deallocate(p4,3);
#endif

#ifdef __BORLANDC__
// 函数均为 non-static
	int* p4=allocator<int>().allocate(5);	// 分配5个int
allocator<int>().deallocate(p4,5);
#endif

#ifdef __GNUC__
// old version
// 函数均为 static
void* p4=alloc::allocate(512);	// 分配512byte
alloc::deallocate(p4,512);
// 这些东西较为古老，仅作参考

// new version
// 函数均为 non-static
void* p4=allocator<int>().allocate(7);	// 分配7个int
allocator<int>().deallocate((int*)p4,7);

// 函数均为 non-static
void* p5=__gun_cxx::__pool_alloc<int>().allocate(9);	// 分配9个int，内存池操作
__gnu_cxx::__pool_alloc<int>().deallocate((int*)p5,9);
#endif
```

### $2.具体使用$

```c++
// 代码
complex* z=new complex(1,2);

// 编译器转为
complex* z;
try{
  void* mem=operator new(sizeof(complex));	// 先allocate
  z=static_cast<complex*>(mem);	// cast
  z->complex::complex(1,2);	// construct
  // 可替换为 new(z) complex(1,2)
}
catch(std::bad_alloc){
  // 失败则不执行construct
}

// array new
complex * z=new complex[3];
delete [] z;		// 创建array会调用3次delete,若没有使用delete [],则只调用一次
// array new 必须保证类型有默认构造函数，否则就会报错
str * s=new str[3]; 	// 无默认构造函数则会报错
// placement new ，将object创建到已经分配好的内存中
char* buf=new char[sizeof(complex)*3];
complex* pc=new(buf)complex(1,2);	// 在给定的buf中构造complex
delete [] buf;
// complex* pc=new(buf)complex(1,2);
// 	|
// 	v
complex *pc;
try{
  void * mem=operator new(sizeof(complex),buf);	
  pc=static_cast<complex*>(mem);
  pc->complex::complex(1,2);
}
// complex* pc=new(buf)complex(1,2);该句只是构造，没有分配内存，因为内存在上一句已经分配好了
```

 

####  $内存池$

> 先分配一大块内存，然后在里面做切割

```c++

```





$对象中的链表相互连接，通过链表来确定包含链表的对象$

> 简单来说，我们用链表连接了分配的各个内存，现在如何用链表反推出内存中的对象本体？

![image-20230226201707877](C:\Users\28635\AppData\Roaming\Typora\typora-user-images\image-20230226201707877.png)

如图节选自ucore

```c++
typedef struct list_enrty{
  list_entry* prev,next;
} list_entry_t;		// 定义一种通用链表，可以放在任意对象中对对象进行连接,甚至可以连接不同类对象
// 这里取ucore中的代码为例
typedef struct free_area{	// 空闲区域头节点
  list_entry_t free_list;
  unsigned int nr_free;
} free_area_t;

struct page{
  list_entry_t page_link;
  ...
};
// 结合上面的图，思考如何轮询所有page
free_area_t free;
list_entry_t* s=&free.free_list;
while((s=s->next)!=&free.free_list){
  page* t=s2p(s,page_link);
}
#define s2page(ptr,member) to_struct(ptr,struct page,member)	// 将指针转为page对象的指针，这里调用了通用宏to_struct
#define to_struct(ptr,type,member) \	// 通用宏，将任意type中的ptr转为type自身的ptr
(type*)((char*)(ptr)-offset(member,type))
#define offset(member,type) \	// 对象成员在对象中的地址偏移
(size_t)(&(((type*)0)->member))
```





## $3.面向对象$

>一些技术

### complex的实现

> 复数的一些实现

```c++
// 首先是.h文件内容
// ps：.h文件中通常不写函数的定义，如果要写，一定要加inline(类中由于是默认inline,故不用加该关键字)
// ps2: 同类的object互为friend(也就是说可以互相直接拿private内容)
class complex
{
public:
	complex(double a=0,double b=0):r(a),i(b){}
	complex(const complex& com);
	complex& operator=(const complex& z);

	complex& operator+=(const complex& com);
	complex& operator+=(const double& a);

	complex& operator-=(const complex& com);
	complex& operator-=(const double& a);

	complex& __doapl(complex* ths, const complex& r);
  
	double real() const;
	double img() const;

	double mod() const;
  
private:
	double r, i;
};

complex operator+(const complex& a, const complex& b);
complex operator+(const complex& a, const double& b);
complex operator+(const double& a, const complex& b);

complex operator-(const complex& a, const complex& b);
complex operator-(const complex& a, const double& b);
complex operator-(const double& a, const complex& b);

complex operator*(const complex& a, const complex& b);
complex operator*(const complex& a, const double& b);
complex operator*(const double& a, const complex& b);

complex operator/(const complex& a, const complex& b);
complex operator/(const complex& a, const double& b);
complex operator/(const double& a, const complex& b);

std::ostream& operator<<(std::ostream& os, const complex& z);

// 接着是.cpp内容
// 复数设计
complex& complex::operator=(const complex& z)
{
	i = z.i;
	r = z.r;
	return *this;
}
complex& complex::operator+=(const complex& com)
{
	r += com.r;
	i += com.i;
	return *this;
}
complex& complex::operator+=(const double& a)
{
	r += a;
	return *this;
}

complex& complex::operator-=(const complex& com)
{
	r -= com.r;
	i -= com.i;
	return *this;
}
complex& complex::operator-=(const double& a)
{
	r -= a;
	return *this;
}
// 实部
double complex::real() const 
{
	return r;
}
// 虚部
double complex::img() const
{
	return i;
}
// 模长
double complex::mod() const
{
	return _sqr_(i * i + r * r);
}

// 加 
inline
complex& complex::__doapl(complex* ths, const complex& r)
{
	ths->r += r.r;
	ths->i += r.r;
	return *ths;
}

// + 重载
complex operator+(const complex& a, const complex& b)
{
	return complex(a.real() + b.real(), a.img() + b.img());
}
complex operator+(const complex& a, const double& b)
{
	return complex(a.real() + b, a.img());
}
complex operator+(const double& a, const complex& b)
{
	return complex(a + b.real(), b.img());
}

// - 重载
complex operator-(const complex& a, const complex& b)
{
	return complex(a.real() - b.real(), a.img() - b.img());
}
complex operator-(const complex& a, const double& b)
{
	return complex(a.real() - b, a.img());
}
complex operator-(const double& a, const complex& b)
{
	return complex(a - b.real(), - b.img());
}

// * 重载
complex operator*(const complex& a, const complex& b)
{
	return complex(a.real() * b.real() - a.img() * b.img(), a.real() * b.img() + a.img() * b.real());
}
complex operator*(const complex& a, const double& b)
{
	return complex(b * a.real(), b * a.img());
}
complex operator*(const double& a, const complex& b)
{
	return complex(a * b.real(), a * b.img());
}

// / 重载
complex operator/(const complex& a, const complex& b)
{
	double t = b.img() * b.img() + b.real() * b.real();
	double real = a.real() * b.real() + a.img() * b.img();
	double img = -a.real() * b.img() + a.img() * b.real();
	return complex(real / t, img / t);
}
complex operator/(const complex& a, const double& b)
{
	return complex(a.real() / b, a.img() / b);
}
complex operator/(const double& a, const complex& b)
{
	double t = b.img() * b.img() + b.real() * b.real();
	return complex(a * b.real() / t, -a * b.img() / t);
}

// 输出
std::ostream& operator<<(std::ostream& os, const complex& z)
{
	if ( z.real() == 0 && z.img()==0) {
		return os << 0;
	}
	else if (z.real() == 0){
		return os << "i " << z.img();
	}
	else if (z.img() == 0){
		return os << z.real();
	}
	return os << z.real() << " + i " << z.img();
}
```



### string的实现

> string实现很有特色，因为要维护point，所以有些技术

```c++
// .h
class str
{
public:
	str();
	str(const char* s);
	str(const str& s);
	str& operator=(const str& s);
	str& operator=(const char* s);
	str& operator+=(const str& s);

	inline int len() { return strlen(data); }
	
	inline char* get_c_str() const 
	{ 
		return data; 
	}


	~str();  // 因为维护了point，所以必须写析构函数
private:
	char* data;

};

str operator+(const str& a, const str& b);

std::ostream& operator<<(std::ostream& os, const str& s);

// .cpp
// string设计
str::str()
{
	data = new char[1];
	*data = '\0';
}
str::str(const char* s)
{
	if (s) {
		data = new char[strlen(s) + 1];
		strcpy(data, s);
	}
	else {
		data = new char[1];
		*data = '\0';
	}
}
str::str(const str& s)
{
	data = new char[strlen(s.data)+1];
	strcpy(data, s.data);
}
str& str::operator=(const str& s)
{
	if (&s == this) {
		return *this;
	}
	if (data) {
		delete data;
	}
	data = new char[strlen(s.data) + 1];
	strcpy(data, s.data);
}
str& str::operator=(const char* s)
{
	if (data) {
		delete [] data;
	}
	data = new char[strlen(s) + 1];
	strcpy(data, s);
	return *this;
}
str& str::operator+=(const str& s)
{
	size_t len = strlen(data);
	char* temp = data;
	data = new char[len + strlen(s.data) + 1];
	strcpy(data, temp);
	strcpy(data + len, s.data);
	delete [] temp;
	return *this;
}
str::~str()
{
	delete [] data;
}

str operator+(const str& a, const str& b)
{
	str t = a;
	return t += b;
}

std::ostream& operator<<(std::ostream& os, const str& s)
{
	//os << s.get_c_str();
	return os << s.get_c_str();
}
```



### 3. stack and heap

> stack是处于某个作用域的scope的一块内存空间。当调用函数时，函数本身也会形成一个stack来放置它所接收的参数以及返回地址。系统自动回收的空间。
>
> heap是由操作系统提供的一块global内存空间，程序可动态分配。简单来说就是需要手动释放的空间。

#### stack object

```c++
class complex{...};
...
{
  complex c(1,2);
}
// c就是所谓的stack object，其生命在作用域scope结束的时候结束，这种作用域内的object，又叫做auto object，因为其被自动清理掉
```

#### stack  local  objects

```c++
class complex{...};
...
{
  static complex c(1,2);
}
// c的生命离开作用域后依然存在，直到程序结束
```

#### global  objects

```c++
class complex{...};
...
static complex c(1,2);  
int main()
{
	...
}
// c在整个程序结束之后结束
```

#### heap  objects

```c++
class complex{...};
...
{
  complex * p=new complex;
  delete p;	// 若没有，则内存泄漏(memory leak)
}
// p在其被delete之后结束,若内存泄漏，则p消失，但是其指向的内存依然存在
```



### 4.智能指针

> 简单来说，就是功能更全面的指针

```c++
template<class T>
class s_p{		// shared_pointer
  public:
  s_p(T* s):p(s){}
  T& operator *() const{ return *p; }
  T* operator ->() const{ return p; }
  
  private:
  T* p;
  long pn;
};
class Foo{
  public:
  void method(){}
};

s_p<double> f(new Foo);
Foo u(*f);
f->method();
// f->method() == p->method()
```

### 5.转换函数

> 当对象需要转型时使用

```c++
class frac{
  frac(int s,int m=1):son(s),mom(m){}
  operator double() const	// 注意，转换函数不需要返回类型
  {
    return double(son)/mom;
  }
  
  private:
  int son;
  int mom;
};
```

### 6.异常处理
```c++
// 异常处理主要是try catch以及throw语句使用
double div(double a,double b)
{
    if(b==0){
        throw -1;
    }
    else
        return a/b;
    catch(...){
        cout<<"mom < 0"<<endl;
    }
}
// try 用于限定catch的场景
```

## variadic templates 数量不定的模板参数
```c++
void print(){
    // 这里必须写一个空实现，来应对print(infos...)中infos为空的情况
}
template<typename T,typename... Types>  // 接受两组模板参数，第一个T，第二个不确定，可以很多 
void print(const T& info,const T&... infos)
{
    cout<<info<<endl;
    print(infos...);    // 这里实际上会递归调用print
}
```







# Effective C++

> 将所有条款精炼一下

##  条款2：少用#define

$主要是类内变量的初始化分析in-class member init$

$1.非静态成员可以直接类内初始化(自然也可以类内声明，类外初始化)$

```c++
class tst{
  public:
  	int a=10;
  	double b=10.0;
};
```

$2.静态成员无法类内初始化(除非是静态常量ints(例如int,char,bool)类型)$

```c++
class tst{
  public:
  static int a=10; // error 静态成员不能类内初始化
  static const int b=10; // ok 静态常量ints可以类内初始化
  static const double c=10.0; // error 静态常量只有ints类型可以类内初始化
};
```

$3.当需要类内常量整型，但编译器不允许直接类内初始化时，使用enum\ hack技术$

> enum hack ： 一个属于枚举类型的数值可以权充ints被使用
>
> enum hack和#define一样不会导致多余的开销

```c++
class tst{
  public:
  	enum {a=10};	// 获得一个类似于#define的常量，但有scope，同时该常量的地址被隐藏
  	int f[a];
};
```

$4.宏定义函数可以被template \ inline函数取代以取得type\ safe$

$看以下例子$

```c++
#define CALL_WITH_MAX(a,b) f((a)>(b)?(a):(b)) 	// 用a和b中较大值来调用函数f
// 这种写法会导致一些问题
int a=5,b=0;
CALL_WITH_MAX(++a,b);	// 这里a被加了2次
CALL_WITH_MAX(++a,b+10);	// 这里a被加了1次
// 期望的结果实际上应该是a被加了一次后与b比较并调用较大的，这里出现了问题

// type safe写法
template<class T>
inline void callWithMax(const T& a,const T& b)
{
  f(a>b?a:b);
}
// 这里即便使用callWithMax(++a,b)无论如何也只会加一次，符合预期
```



## 条款3：多用const

$1.尽量让函数返回常量值$

>避免用户的逆天操作

```c++
// 例如做一个rational number的操作
class r_n{...};
r_n operator*(const r_n& a,const r_n& b);	// 如此写法其实一般来讲没问题，但如果有人做以下操作
r_n a,b,c;
(a*b)=c;	// 这样的话就会造成世界大战，相当危险
const r_n operator*(const r_n& a,const r_n& b);	// 这种写法就不会有困扰，毕竟没人会拿返回值来当变量操作
```

$2.常量成员函数不能更改non\_static\ member \ value$

> 常量成员函数：可以被const object调用的成员函数

> 字面意思，符合bitwise(成员函数不更改对象的任何成员变量(static除外))

$C++本身是bitwise的，但会有一些特别情况：非完备的const性质仍能通过bitwise测试。$

$例如object内包含了一根指针，但并不包含指针所指物，而有一个成员函数改变了指针所指物的话，这样的成员函数$

$称不上'const的'，但可以通过bitwise测试 $

```C++
class txt{
  public:
  char& operator[](std::size_t position) const
  {return ptxt[position];}
  private:
  char* ptxt;
}
const txt f("hello");
char* p=&f[0];
p[0]='j';		// 于是f种的hello变成了jello
```

$由于有这样的例子，产生了logical\ constness,也就是允许const成员函数可以修改所处理对象内的bits，前提是不被$

$客户端侦测出$

$但有时我们在使用常量成员函数时需要修改非静态成员变量，但此时我们会被编译器的bitwise机制给约束$

```c++
class txtBlock{
  public:
  size_t length() const;
  private:
  char* p;
  size_t len;
  bool isValid;
};
size_t txtBlock::length()const
{
  if(!isValid){
    len=strlen(p);		// error 常量成员函数不能修改非静态成员变量	
    isValid=true;			// 同上
  }
  return len;
}
// 以上例子明显被客户端(编译器)给侦测到非bitwise,但事实上修改是可以接受的，或者说必要的，我们此时希望通过编译，就可以使用关键字mutable
class txtBlock{
  public:
  size_t length() const;
  private:
  char* p;
  mutable size_t len;	// 如此一来，即便是在const成员函数中，该变量仍然可以修改
  mutable bool isValid;	// 同上
};
```

$3.避免const成员函数和non-const成员函数的重复性$

> 有时写两类成员函数要写大量相同的操作，此时可以在non-const函数中调用const函数来解决重复性

```c++
class txt {
public:
	
	txt(int u):p(u){}

	const int& self() const
	{
		cout << "const成员函数" << endl;
		// 操作1
		// 操作2
		// 操作3
		// 操作n
		return p;
	}
	int& self()
	{
		return const_cast<int&>(static_cast<const txt&>(*this).self());
    // 这里的static_cast<const txt&>是必要的，不然会递归调用non-const函数，成死循环，加了转义符后直接调用const函数，最后返回再去除const即可
    
    // 疑问：能否只写const函数？因为const obj和non-const obj都能调用const函数。
    // 答：不能，因为返回值可能不同.
    // 例如我定义 const T& f() const 这样的话凡是调用该函数都无法修改成员变量，若我希望我的non-const obj能通过f修改自己的成员变量，就会失败，这样的话，缺少T& f()的定义是不合理的
    // 同理 T& f() const 这样的定义会导致限定符丢弃，这样const obj就不能发挥作用
    
    // 疑问：能否用const成员函数调用non-const成员函数来实现？
    // 答：不能，因为const成员函数的规则就是不能改变成员变量，但non-const成员函数并无此规则，因此const调用non-const有可能因为non-const改变成员变量而引发不好的结果
    
	}
private:
	int p;
};
```



## 条款4：确定对象被使用前已经初始化

$1.初始化不是赋值$

```c++
class tst{
  public:
  
  tst(const int& u,const int& v)
  {
    a=u;	// 典型的赋值操作，不算初始化
    b=v;
  }
  tst(const int& u,const int& v):a(u),b(v){}	// 使用成员初值列完成初始化动作
  tst():a(0),b(0){}		// 默认构造时，内置类型必须显式初始化，自定义类型则可以直接不带参数(通常有默认构造)
  
  int a;
  int b;
}
```



$2.不同编译单元之间确保预期顺序初始化的方法$

> 类内的成员初始化是依照顺序，但不同编译单元的对象初始化顺序则完全无法确定。

$C++中的规定:local\ static对象(函数内的static对象，其他的static对象叫non-static对象)在其函数调用时$

$如果发生定义则被初始化$

$因此想到在类内使用local\ static来定义对象作为返回值以确保其被调用时必然已经初始化$

```C++
// A.hpp
class A{};
A& temp()
{
  static A f;
  return f;
}

// B.hpp                                                                                                                                                                                                                                                       
class B{};
B::B(params)
{
  ...
  int a=temp().fku();
	...
}

```


## 条款5：了解C++默默编写并调用了哪些函数
>创建一个空类，编译器会自动帮你写default构造函数、copy构造函数、析构函数以及copy assignment操作符
$1.reference一旦绑定便无法指向别的对象$


## 条款6：若不想使用编译器自动生成的函数，就明确拒绝
>通过上一条款，我们知道创建C++对象即使不创建构造函数，编译器也会自动帮忙创建，因此如果希望创建的对象是独有的（无法赋值给别的对象），这就需要将copy构造函数和copy assignment操作符写到private中且空实现
```c++
class tst{
private:
tst(const tst&);  // 如此一来，别的对象无法调用tst的copy构造函数，且即便是friend或成员函数调用，由于是空实现，也不会产生任何影响
tst& operator=(const tst&);
};
```
$以上方法在一般情况下是好的，但如果成员函数调用或者friend调用private中的构造函数，那么链接器就要出问题，所以把这种可能结果转移到编译期是比较好的，只需要一个base class(uncopyable函数)$
```c++
class uncopyable{
protected:
uncopyable(){}
~uncopyable(){}
private:
uncopyable(const uncopyable&);
uncopyable& operator=(const uncopyable&);
};
class HomeForSale:private uncopyable{
...
};   // 如此一来，HomeForSale这个obj便无法被copy了
```

## 条款7：为多态基类声明virtual析构函数
>如果对象之间有继承关系，就必须要注意其释放是否完全
$1.任何基类，最好将析构函数写为virtual的
```c++
// 举一个反例
class base{
public:
base();
~base();
private:
int a;
int b;
};
class drived:public base{
public:
doubl c;
};
base* p=getdrived();
...
delete p;   // 此时由于p是基类指针派生的派生指针，此时仅会析构掉base类里的内容，而derived中独有的内容又没有析构，造成局部销毁，内存泄漏应运而生
```
$简单来说，如果派生类指针转为基类指针并释放，如果基类的析构函数是non-virtual，那么只会释放掉基类的所有成员，但派生类(独占)的成员将不会被释放，也就造成了局部销毁，进而导致内存泄漏

```c++
// 抽象类的析构技法
class base{
    public:
    virtual ~base()=0;        // 如果希望一个类是抽象类，但期内又没有纯虚函数，可以把虚函数写成纯虚函数
};
// 把基类的析构函数写成纯虚函数后，要注意派生类在析构时会在析构函数中调用基类的虚构函数，因此基类的析构函数必须有实现，只需写个定义式即可
base::~base(){}
```

$但如果不为了实现多态或者基类的话，没必要写虚函数，因为会多vptr指针，导致对象代码膨胀
$总结：任何要作为基类的class以及要实现多态的class，其析构函数都写成虚函数，否则别写成虚函数

## 条款8：别让异常逃离析构函数
>如果析构函数中有异常抛出，那么就在析构函数中捕获处理(吞下或结束程序)，而不要脱离析构函数

## 条款9：不要在构造和析构的过程中调用virtual函数
$1.在构造函数中调用virtual函数$
$如此操作，在derived class中会首先调用base class的构造函数，在base class构造期间，derived class 会被认为是base class，如果base class调用了virtual函数(且为derived class独有)，则相当于调用了derived class的未初始化的对象，造成未定义结果




# 设计模式

## 1 Singleton模式

>