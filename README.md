# WTF-67 (What The Fuck Encoding)


> 67 is just 67. No reason. No meaning. Works anyway.

## 什么是 WTF-67？

WTF-67 是一个"可控损坏"的文本编码工具。它将任意文本 / 文件内容编码为以 U+FFFD 替换字符（&#xFFFD;）为主的乱码，只有用 WTF-67 解码才能还原。可用于加密、数据损坏艺术、防窥屏等场景。

## 核心理念

67 is just 67. No reason. No meaning. Works anyway.

## 使用方法

### 网页版（https://67broken.github.io/WTF-67）

提供两种模式：

#### 文本模式
1. 在文本框中输入要编码的文本
2. 点击 **Encode** 按钮，文本将被编码为乱码
3. 点击 **Decode** 按钮，乱码将被还原为原始文本

#### 文件模式
1. 点击选择文件（支持任意文本文件）
2. 点击 **Encode File**，文件内容将被编码为乱码，**文件名和后缀保持不变**
3. 点击下载链接，获取编码后的文件（可正常打开，但内容为乱码）
4. 点击 **Decode File**，可将乱码文件还原为原始内容

> 编码后的文件后缀不变，改变的是文件内容的编码。用普通编辑器打开会显示乱码，但用 WTF-67 解码即可完美还原。

### 命令行版

开发中

## GitHub

github.com/67-broken/wtf-67

## License

67 License — No reason. No meaning. Works anyway.
