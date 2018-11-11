# windows
## 下载脚本文件```record-streamlink.py```
## 安装Python 3
官网地址：https://www.python.org
注意安装时候要安装pip
## 拷贝如下代码到temp.bat文件中，执行
```
@echo off
python -m pip install --upgrade pip
pip install streamlink
streamlink
pause
```
如果最后一行不是提示``` ‘streamlink’ 不是内部或外部命令，也不是可运行程序或批处理文件。```即为Streamlink安装成功。
安装不成功请使用VPN进行操作
## 下载ffmpeg
官网地址：http://ffmpeg.org/
下载后解压，将bin文件夹内部的ffmpeg.exe拷贝到脚本文件同目录下
## 修改脚本文件部分参数
右键 --> edit with IDLE --> edit with IDLE x.x
按照提示修改相应参数
双击脚本文件运行即可。

# 注意事项
## 结束主进程后，后台有可能有ffmpeg进程残留。请手动关闭，不影响录制文件。