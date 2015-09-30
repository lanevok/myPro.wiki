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