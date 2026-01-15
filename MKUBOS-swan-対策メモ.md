# cmake がうまくいかない時
とりあえずアップデートする  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
sudo apt update
```

そもそもcmakeがない  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
sudo apt install -y build-essential cmake gfortran git libtinfo5 libncurses5
```

libidn.so.11 見つからないって言われた時（Ubuntu 22.04 / 24.04 以降の場合）  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
wget http://archive.ubuntu.com/ubuntu/pool/main/libi/libidn/libidn11_1.33-2.2ubuntu2_amd64.deb
sudo dpkg -i libidn11_1.33-2.2ubuntu2_amd64.deb
rm libidn11_1.33-2.2ubuntu2_amd64.deb
```

# Vitis うまく動かない時
## カスタムプラットフォームを作る際に、XSAファイルを指定しても下のOperation systemとProcesser選ぶところがグレーアウトしている時
- xsctない説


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