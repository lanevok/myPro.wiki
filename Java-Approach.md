　
# Java コーディング技法

## はじめに

この記事を読むのに適している人
* Javaでの導入部で最低限なコーディング技法を学びたい。
* 競技プログラミングにおける基礎的なコーディング技法を知りたい。
* C言語習得でJavaに移行してみたい。

この記事を読むのに適していない人
* Javaまたプログラミングは得意と言える。
* オブジェクト指向プログラミングを容易にできる。
* プログラミングを始めたばかり。

## 雛形
``` java
public class Sample {
	public static void main(String[] args) {
		System.out.println("Hello World!");	
	}
}
```
※ソースファイル名はSample.javaとした。大文字から始めるのが普通。  
`public class` 直後の名前とファイル名を合わせないといけない。  
コンパイルするとSample.classという実行ファイルが形成される。
実行すると
> Hello World!

が出力される。(詳細は出力コラムで)

## 型宣言
``` java
boolean flag;                         // boolean(ブーリアン)型(真=true,偽=false)
String letter1 = "abcd";              // 文字列を扱うString型が存在する(charは文字型)
char[] letter2 = {'a','b','c','d'};   // char型配列 文字を配列に代入するので文字列が表現できる
int[] array1 = new int[10];           // array1という名前のint型配列(基本,一般)
int[] array2;  array2 = new int[10];  // これもint型配列(分けたいとき)
int array3[] = new int[10];           // これもint型配列(あまり書かない)
int[][] matrix = new int[10][10];     // int型2次元配列(行列)
final int N = 10;                     // 定数設定(初期化後変更不可,C言語のconstと同様)
```
  
## 入力
下準備は、次の通り。
``` java
import java.util.Scanner;       // C言語でいう #include<stdio.h>
Scanner stdIn = new Scanner(System.in);
```
eclipse なら2行目を入力後フラグが立つので、インポートすればよい。
実際に入力を受け取るには(C言語でいうscanf)

一行で入力を書きたい場合は次の通り。
``` java
java.util.Scanner stdIn = new java.util.Scanner(System.in);
```

　
``` java
int n1 = stdIn.nextInt();   // int型の整数値を読込、int型の変数nに代入
int n2 = Integer.parseInt(stdIn.next());  // これもint型整数の読込
```
上記は、
> 48 293 2

のようにスペース区切りで使用可能。(nextはスペース区切りまで見ると解釈)
> 3,5

のように , (カンマ) 区切りの読込がしたい場合は、
``` java
Scanner stdIn1 = new Scanner(System.in);
Scanner stdIn2 = new Scanner(stdIn1.next().replaceAll(","," "));
System.out.println(stdIn2.nextInt()+" "+stdIn2.nextInt());
```
である。または
``` java
String[] s = stdIn.next().split(",");
System.out.println(s[0]+" "+s[1]);
```
であるが、ただコレはint型ではなく、String型を出力している。(詳細については型変換コラムで)  
1行すべて文字列として読込したい場合は、
``` java
String s = stdIn.nextLine();  // nextLineで改行文字まで読み込み
```
文字処理に関してはコレらも使える。
``` java
char[] letter = stdIn.next().toCharArray();   // 文字列を1字ずつchar型配列に格納
int key = System.in.read();                   // 文字1文字だけ入力して処理したい
```
`next()` というのは空白区切りまでということ。  
よくある問題として「入力の最後まで処理せよ」は、
``` java
while(stdIn.hasNext()){     // hasNextを使ってwhireループにする
  System.out.println(stdIn.nextInt());
}
```
である。  
他、整数で int 型に収まらないのなら long 型を試すとよい。  
> 入力について他にもこんな書き方があるので紹介。
``` java
InputStreamReader stdIn = new IntputStreamReader(System.in);
```
または
``` java
BufferedReader stdIn = new BufferdReader(new InputStreamReader(System.in));
```
と書き、
``` java
int key = stdIn.read();
```
とすると、1文字入力が出来たりする。

## 出力
``` java
System.out.println("Hello World!");   // printlnのlnで改行
System.out.print(a[i]);               // これだと、配列aのi番目を改行なしで出力
System.out.println("("+x+","+y+")");  // "(" と x と "," と y と ")" を+で繋いで書く
System.out.printf("%2d\n",num);       // 変数numを2桁で表示(C言語と同じ記法が出来る)
```
ちなみに上記の3行目の出力はこのようになる。
> (12,3)

他には
``` java
boolean f = true;
System.out.println(f?"YES":"NO");   // boolean型fがtrueならYES出力,falseならNO出力
```
などや、コンソール出力でなくファイル出力したい場合は、
``` java
System.setOut(new PrintStream(new File("result.txt")));  // System.outの先を設定できる。
```
で出来る。  
`System.out` と書くのが面倒なら、
``` java
import static java.lang.System.out;
out.println("Hello World!");
```
っていうことも出来る。

## 演算
java.lang.Mathクラスは結構使えるので紹介。
``` java
int max = Math.max(a,b);      // 最大値 : aとbの最大値をmaxに代入
max = Math.max(max,c);        // 最大値を更新する記述方法
int min = Math.min(a,b);      // 最小値
int ans1 = Math.abs(x);       // 絶対値 : xが負なら-1をかける
double ans2 = Math.floor(x);  // 切り捨て
double ans3 = Math.ceil(x);   // 切り上げ
double ans4 = Math.round(x);  // 四捨五入
double pow = Math.pow(a,b);   // 累乗 : aのb乗
double ans5 = Math.sqrt(x);   // 平方根 : √x
double ans6 = Math.sin(rad);  // 正弦 (余弦,正接もある) ちなみに、ラジアン表記
double sin30 = Math.sin(30*(Math.PI/180));  // sin30°がコレで求まる (Math.PI=円周率)
```
桁数判定を行いたいときは、
``` java
int digits1 = String.valueOf(x).length();  // int型xをString型にしその長さを測る
int digits2 = (int) Math.log10(x)+1;       // Mathクラスにある自然対数log10に1足す(キャストは次に示す)
```

## 変換
* 型  
  
型変換(キャスト)の方法を示す。一般に int型 へ型変換したいのなら `(int)` 付加すれば良い。  
ただ文字型と数値型などの型変換は、少し複雑であるので以下に示す。
``` java
double a;
int b = (int) a;  // double --> int (小数点切り捨て)
String letter1 = "123";
int x = Integer.parseInt(letter);   // String --> int
double y = Long.parseLong(letter);  // String --> long
char[] letter2 = letter1.toCharArray(); // String --> char[]
letter1 = String.valueOf(letter2);  // char[] --> String
```
  
* 加工(文字列)
  