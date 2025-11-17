swanを修正してみましょう。解析方法や改善方法の案を以下に示します。  

## 1. Profiling
まず、各マクロを実行する時にどのくらいの時間が掛かっているのかを調べてみましょう。  
MKUBOSのswanを実行する場所に、`xrt.ini`というファイルを新規作成します。  
`xrt.ini`の内容は以下のようにしてください。  
```bash
[Debug]
profile=true
timeline_trace=true
data_transfer_trace=fine
opencl_trace=true
stall_trace=all
```

swanを実行すると、Profile機能をONにしてswanが実行されます。  
Profile機能がONになっていると、実行時間が長くなる傾向があります。  
`xrt.run_summary`と`summary.csv`というファイルがMKUBOSのswanの実行場所にできます。  

できた２つのファイルを自PCのに移動させます。  
```bash
scp petalinux@192.168.1.100:~/xrt.run_summar .
scp petalinux@192.168.1.100:~/summary.csv .
```

`xrt.run_summar`と`summary.csv`を置いた場所で以下のコマンドを実行します。  
```bash
vitis_analyzer xrt.run_summary &
```

Summaryを確認しましょう。  
画像

Timeline Traceを確認しましょう。
画像

## 2. 並列化
Profileを確認すると、matmul (行列・ベクトル乗算)に最も時間がかかっていることがわかります。  
[言語モデルを高位合成でFPGAに実装してみた](https://zenn.dev/turing_motors/articles/82505880d27d65)にあるswanのブロック図を以下に示します。  
![ブロック図](https://github.com/user-attachments/assets/96c51366-2590-458f-b011-4af7dd41edec)  
これを見ると、以下の２か所が並列化できそうです。  
1. QKV Attention機構のmatmul計算部分
2. SwiGLUの前段のmatmul計算部分

### 2.1 ハードウェアファンクションの複製 
FPGAに実装されているmatmulファンクションを３つに増やします。  
Vitisのswan_system_hw_linkタブを開き、kernel_matmulのCompute Unitsの数を3にします。  
![画像](https://github.com/user-attachments/assets/c7b7b4a6-ca1a-4178-9b8f-cb9dfc33e465)  

また、PS DDR4メモリのアクセスを分散させるために、`connectivity.cfg`ファイルをコンパイルオプションに追加する必要があります。  
`connectivity.cfg`というファイル名のファイルを新規作成し、内容は以下のようにしてください。  
```bash
[connectivity]
sp=kernel_matmul_1.i_vec:HP0
sp=kernel_matmul_1.i_mat:HP0
sp=kernel_matmul_1.o_vec:HP0

sp=kernel_matmul_2.i_vec:HP1
sp=kernel_matmul_2.i_mat:HP1
sp=kernel_matmul_2.o_vec:HP1

sp=kernel_matmul_3.i_vec:HP2
sp=kernel_matmul_3.i_mat:HP2
sp=kernel_matmul_3.o_vec:HP2
```

`connectivity.cfg`ファイルを適当な場所に置き、`swan_system_hw_link`を右クリックし、`C/C++ Build Setting`を開き、`Setting`で添付写真のようにオプションを追加します。  

### 2.2 

## 3. 効率化

