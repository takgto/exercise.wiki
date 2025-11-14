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

swanを実行すると、`xrt.run_summary`と`summary.csv`というファイルがMKUBOSのswanの実行場所にできます。これを自PCに移動させます。  
```bash
scp petalinux@192.168.1.100:~/xrt.run_summar .
scp petalinux@192.168.1.100:~/summary.csv .
```

`xrt.run_summar`と`summary.csv`を置いた場所で以下のコマンドを実行します。  
```bash
vitis_analyzer xrt.run_summary &
```

## 2. 並列化


## 3. 効率化

