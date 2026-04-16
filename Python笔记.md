## 第一章——基础知识

1、Hello World

```python
print(HelloWorld)
```



## 第二章——Python序列

### 1、列表的创建和删除

```python
a_list=['a','b','c']#利用=直接赋值

a_list=list((3,4,5,6,7,8))#利用list（）函数

a_list=list(range(6))#list（）函数返回一个列表，其括号内参数为元组、range对象、字符串或者其他可迭代对象

delete a_list
```

### 2、列表元素的增加

使用+和append

```python
a_list=[3,4,5,6]
a_list=a_list+[7]
>>>a_list
[3,4,5,6,7]
a_list.append(7)
>>>a_list
[3,4,5,6,7,7]
```

-    +和append()这两种方法的差异：
  - 用+的形式为列表增加新元素实际上并不是真的为列表添加元素，而是创建一个==新列表==，并将原列表和新元素依次复制到新列表的内存空间。由于涉及大量元素的复制，该==操作速度较慢==，在涉及大量元素添加时不建议使用该方法。
  - 使用列表对象的append()方法，原地修改列表，是真正意义上的在列表尾部添加元素，速度较快，推荐使用



使用extend()方法可以将另一个迭代对象的所有元素添加到该列表,不改变内存首地址，属于原地操作

```python
a_list.extend([8,9])
>>>a
[3,4,5,6,7,7,8,9]
```

使用insert()方法可以将元素添加到列表的指定位置,insert()涉及到元素的大量移动，速度较慢

```python
a_list.insert(3,0)
>>>a_list
[3,4,5,0,6,7,7,8,9]
```

利用乘法来扩展列表，属于创建新列表，并不是原地扩展

```python
alist=[3,5,7]
blist=alist
>>>id(alist)=id(blist)
True
alist=alist*3
>>>alist
[3,5,7,3,5,7,3,5,7]
>>>id(alist)!=id(blist)
False
```

使用del()命令删除列表中某个元素或者整个列表

```python
alist=[3,5,7]
del alist[1]
>>>alist
[3,7]
```

使用pop()方法删除并返回指定（默认最后一个）位置上的元素

```python
alist=list((3,5,7,9,11))
alist.pop()
>>>alist
[3,5,7,9]并返回11
alist.pop(1)
>>>alist
[3,7,9]并返回5
```

使用remove()方法删除首次出现的指定元素

```python
alist=[3,5,7,9,7,11]
alist.remove(7)
>>>alist
(3,5,9,7,11)
```

<img src="/Users/dal1/Library/Application Support/typora-user-images/image-20241206171110455.png" alt="image-20241206171110455" style="zoom: 33%;" />

<img src="/Users/dal1/Library/Application Support/typora-user-images/image-20241206171229232.png" alt="image-20241206171229232" style="zoom:33%;" />

<img src="/Users/dal1/Library/Application Support/typora-user-images/image-20241206171402732.png" alt="image-20241206171402732" style="zoom:33%;" />

可以用切片来决解此问题，也可以采用从后往前删的方法来解决此问题



使用index()方法可以获取指定元素首次出现的下标，count()可以统计指定元素在列表中出现的次数



判断成员是否在列表内

1、用count()函数，如果返回值为0则代表列表中无该元素，反之则表示存在

2、使用in或not in关键字，返回结果为True或False

```python
alist=[1,2,3]
1 in alist
#True
4 not in alist
#True
```



### 3、切片

数组名[切片开始位置（默认为0）:切片截止位置（==但不包含==，默认为列表长度）:步长（默认为1 当步长省略时也可以省略最后一个冒号）]

使用切片来截取列表中的任何部分，得到一个新列表。

切片操作不会因为下标越界而抛出异常，而是简单的地在列表尾部截断或者返回一个空列表，代码具有更强的健壮性。

```python
alist=[3,4,5,6,7,9,11,13,15,17]
>>>alist[::]
[3,4,5,6,7,9,11,13,15,17]
>>>alist[::-1]
[17,15,13,11,9,7,6,5,4,3]
>>>alist[3:6]
[6,7,9]
>>>alist[0:100:1]
[3,4,5,6,7,9,11,13,15,17]
>>>alist[100:]
[]
```

通过切片来增加、修改、删除列表中部分元素。

```python
alist=[3,5,7]
alist[len(alist):]=[9]
>>>alist
[3,5,7,9]
alist[:3]=[1,2,3]#给alist截止位置为3的切片赋值[1,2,3]
>>>alist
[1，2，3，9]
alist[:3]=[]
>>>alist
[9]
--------------------------------------------
alist=[0,1,2,3,4,5,6,7,8,9]
alist[::2]=[0]*(len(alist)//2)
>>>alist
[0,1,0,3,0,5,0,7,0,9]
--------------------------------------------
alist=[3,5,7,9,11]
del alist[:3]
>>>alist
[9,11]
```

==切片返回的是列表元素的浅复制==

### 4、列表排序

使用列表对象的sort()方法

```python
alist=[3,5,11,4,6,10,8]
alist.sort()
>>>alist
[3,4,5,6,8,10,11]#默认为升序排序
alist.sort(reverse=True)
>>>alist
[11,10,8,6,5,4,3]
```

使用内置函数sorted()，与sort()方法不同，sorted()返回新列表，不对原列表进行任何修改

```python
sorted(alist)
sorted(reverse=True)
```

使用列表对象的reverse()方法将列表元素位置反转

```python
alist=[3,5,7,1,9]
alist.reverse()
>>>alist
[9,1,7,5,3]
```

类似于sort()和sorted()，reversed()函数返回一个逆序后的新列表，不对原列表进行修改

```python
newlist=reversed(alist)
```

### 5、常用内置函数

```python
zip(列表1，列表2，...)
#将多个列表或元组对应位置的元素组合为元组并返回包含这些元组的列表（python2）或zip对象（python3）
```

```python
enumerate（列表）
#枚举列表元素，并返回枚举对象，枚举对象中每个元素是包含下标和元素值的元组
```

### 6、列表推导式

基本形式：变量 for 变量  in 迭代对象

举例1:

常规写法

```python
list_1=[]
for x in range(9):
  list_1.append(x)
print(list_1)
```

推导式写法为:

```python
list_1= [x for x in range(9)]
print(list_1)
```

举例2：

常规写法：

```python
list_2=[]
for x in range(9):
  if x % 2 == 0:
    list_2.append(x)
print(list_2)
```

列表推导式写法：

```python
list_2 = [x for x in range(9) if x%2 == 0 ]
print(list_2)
```

举例3:

常规写法：

```python
list_3=[[1,2,3],[4,5,6],[7,8,9]]
list_4=[]
for y in list_3:
  for x in y:
    if x%2==0:
      list_4.append(x)
print(list_4)
```

列表推导式写法：

```python
list_3=[[1,2,3],[4,5,6],[7,8,9]]
list_4=[x for y in list_3 for x in y if x%2==0]#从左到右依次递进
print(list_4)
```

### 7、元组

与list（）类似，tuple（）可以将其他其它类型序列转换为元组

若要创建只包含一个元素的元组，需要在元素后面加一个逗号

```python
atuple=(4,)
```

序列解包

```python
keys=['a','b','c','d']
values=[1,2,3,4]
for k,v in zip(key,values):
  print k,v

a 1
b 2
c 3
d 4
```

### 8、字典

dict={键1 ：值1，键2：值2，......}

```python
>>>dict[key1]
value1
```

### 9、复杂数据结构

```python

```



## 第三章——选择与循环

案例1:计算1+2+3+...+100的值

方法一：

```python
s=0
for i in range(1,101):
  s+=i
print(s)
```

方法二：

```python
print(sum(range(1,101)))
```

案例2:输出序列中的元素

方法一：

```python
a_list=['a','b','dali','z','example']
for i,v in enumerate(a_list):
  print('列表第'，i+1,'个元素是：',v)
```

方法二：（可读性较差）

```python
a_list=['a','b','dali','z','example']
i=0
length=len(a_list)
while(i<length):
  print('列表第',i+1,'个元素是：',a_list[i])
  i+=1
```

案例3:输出水仙花数（水仙花数：1个3位二进制数，其各位数字的立方和恰好等于该数本身。例如153是水仙花数，因为153=1^3^+5^3^+3^3^）

```python
for i in range(100,1000):
  ge = i%10
  shi=i//10%10
  bai=i//100
  if ge**3+shi**3+bai**3==i:
    print(i)
```

案例4:生成一个含有20个随机数的列表，要求元素不重复，元素介于1～100之间

```python
import random
list=[]
while 1 :
  if len(list)==20:
    break
  x=random.randint(1,100)
  if x not in list:
    list.append(x)
print (list)
```

案例5：计算组合数C^i^~n~

## 第四章、字符串与正则表达式

### 1、字符串

对于短字符串，将其赋值给多个不同对象时，内存中只有一个副本，多个对象共享该副本，但这一点并不适用于长字符串，长字符串不遵循驻留机制。

字符串格式化

![image-20241215144304146](/Users/dal1/Library/Application Support/typora-user-images/image-20241215144304146.png)

![image-20241215144328258](/Users/dal1/Library/Application Support/typora-user-images/image-20241215144328258.png)

```python
x=1235
so="%o"%x
>>>so
"2323"

se="%e"%x
>>>se
"1.235000e+03"

>>>chr(ord("3")+1)#chr()返回ascii码对应的字符，ord（）返回字符对应的ascii码
"4"
>>>"%s"%65#类似于str(65)
"65"

>>>"%d,%c"%(65,65)#按位置对应
"65,A"
```

常用方法

1

```python
s.find()#返回元素第一次出现的下标，不存在则返回-1
s.rfind()#同上，从尾部向前查找
s.index()#返回第一次出现的下标，不存在时抛出异常
s.count()#统计子字符串出现次数
```

2

```python
s.split()
s.partition()
s.rpartition()
```

3、join()

```python
lst=['apple','peach','banana','pear']
sep=','
s = sep.join(lst)
#s="apple,peach,banana,pear"
```

相比于使用+，join（）方法效率更高

4、

```python
s.lower()#转小写
s.upper()#转小写
```

5、replace()

```python
s.replace("替换前","替换后")
```

可变字符串



### 2、正则表达式

Level1-固定的字符串

要求：确定字符串中是否有123456

```python
import re
text = '小明身高：178，体重：168，学号：123456，密码：9527'
print(re.findall(r'123456',text))
```

Level2-某一类字符

要求：找出单个的数字

```python
import re
text = '小明身高：178，体重：168，学号：123456，密码：9527'
print(re.findall(r'\d',text))
```

Level3-重复某一类字符

要求：找出所有的数字，比如178，168，123456，9572等

```python
import re
text = '小明身高：178，体重：168，学号：123456，密码：9527'
print(re.findall(r'\d+',text))
```

Level4-组合level2

要求：找出座机号码

```python
text="小明电话是18712345678，他还有一个电话号码是18888888888，他爱好的数字是0123456，他的座机是0571-99999999"
print(re.findall(r"\d{3,4}-\d{8}",text))
```

Level5-多重情况

要求：找出手机号码或手机号码

```python
import re
text="小明电话是18712345678，他还有一个电话号码是18888888888，他爱好的数字是0123456，他的座机是0571-99999999"
print(re.findall(r"\d{3,4}-\d{8}|1\d{10}",text))
```

Level6-限定位置

要求：在句子开头的手机号码或座机

```python
import re
text="18712345678，他还有一个电话号码是18888888888，他爱好的数字是0123456，他的座机是0571-99999999"
print(re.findall(r"^\d{3,4}-\d{8}|^1\d{10}",text))
```

level7内部限定

要求：找出形如barbar，dardar的前后三个字母重复的字符串

```python
import re
text = 'barbar carcar harhel'
print(re.findall(r"(\w{3})(\1)",text))
```

