# 

# XRTコマンド
適当な場所に移動してXRTをダウンロードします。コマンドは以下です。  
```bash
wget -O xrt_202220.2.14.354_20.04-amd64-xrt.deb "https://www.xilinx.com/bin/public/openDownload?filename=xrt_202220.2.14.354_20.04-amd64-xrt.deb"
```
`xrt_202220.2.14.354_20.04-amd64-xrt.deb`というファイルができるので、それをインストールします。  
```bash
sudo apt update
```
この後に、以下のコマンドを使ってください。  
```bash
sudo apt install ./xrt_202220.2.14.354_20.04-amd64-xrt.deb
```
`/opt/xilinx/xrt/`ディレクトリができます。以下のコマンドと再起動が多分必要。（再起動後にコマンド？）  
```bash
sudo /opt/xilinx/xrt/setup.sh
```