起動(大学PC,cygwin)
```
$ startxwin &
...
$ idle &
```
計算
```python
>>> 1/3
0
>>> 4/3
1
>>> 1.0/3
0.333333333333
```

出力
```python
print "Hello World"
print 'Hello World'
print "I'm tired."
```
for文
```python
for i in range(10):
    print i

for i in range(10):
    print "i = ",i," i*i = ",i*i

for i in range(10):
    print "i = ",i," i*i = ",i*i
    print "continue"
print "finish"
```
コメント
```python
# comment

# hello print
print "hello"
```
標準入力
```python
string = raw_input("input string : ")
print string
```
型変換
```python
string = raw_input("input string : ")
number = int(string)
for i in range(number):
    print string
```
数える系
```python
>>> a = "Hello"
>>> len(a)
5
>>> "7847687467476476345".count("7")
6
>>> "7847687467476476345".count("7")
3
```
文字列変換
```python
>>> "Hello".lower()
'hello'
>>> "Hello".upper()
'HELLO'
```
検索
```python
>>> "00O000".find("O")
2
>>> "000000".find("0")
-1
```
置換
```python
>>> "This is a pen.",replace("pen","book")
'This is a book."
```
加工
```python
>>> "This is a pen.".split()
['This', 'is', 'a', 'pen']
```
for文パート2
```python
for i in [3,5,6,7]:
    print i
for i in "apple":
    print i
for i in ["Apple", 3.14, 14, True]:
    print i
```
if文
```python
x = 100
if(x>100):
    print "a"
elif(x==100):
    print "b"
else:
    print "c"
```
リスト操作
```python
>>> range(10)
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
>>> range(1,11)
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
>>> range(1,11,3)
[1, 4, 7, 10]
>>> range(1,17,4)
[1, 5, 9, 13]
```