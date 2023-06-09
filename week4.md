[ChatGPT LINE機器人創建教學，教你打造個人專屬LINE AI 助理隨時都能聊](https://mrmad.com.tw/chatgpt-line-robot-creation-teaching)

[OpenAI Translator 基於 ChatGPT API 的翻譯擴充功能](https://www.kocpc.com.tw/archives/482936)
``` html
wget https://repo.anaconda.com/miniconda/Miniconda3-py310_23.1.0-1-Linux-x86_64.sh

bash Miniconda3-py310_23.1.0-1-Linux-x86_64.sh

/root/miniconda3/bin/conda config --set auto_activate_base false

vim .bashrc

export PATH=$PATH:/root/miniconda3/bin

source .bashrc

conda init

conda create -n mypython3.10 python=3.10
```
![223916169-7c2507f0-cec4-4541-8443-2289ed335536](https://github.com/Sakura01210/note1/assets/79677919/02f30991-9d0e-441d-90c3-62e90bd4a6a8)
``` html
exit

su

conda activate mypython3.10

yum install git-all

pip install git+https://github.com/openai/whisper.git 
```
### 用WINSCP去老師的載test_whisper，再去載一個沒字幕的MP4，全部放到虛擬機裡面(winSCP)，開另一個視窗
``` html
cd test_whisper/

cp gen.py ../

vim gen.py 失敗就在/home/zxcv/test_whisper/裡面修改(更改MP4的檔名，改成自己的)
```
### 喚回原本的視窗
``` html
sudo yum install epel-release

sudo yum localinstall --nogpgcheck https://download1.rpmfusion.org/free/el/rpmfusion-free-release-7.noarch.rpm

sudo yum 安裝 ffmpeg ffmpeg-devel

sudo  install ffmpeg

cd /home/zxcv

gen.py
```