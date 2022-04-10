# 灰度变换
### 经验公式
对于（R，G，B）像素，我们认为它的灰度值为 Gray = 0.299 R + 0.587 G + 0.114 B。这是根据心理学研究得出的经验结果。
### 算数平均
对于（R，G，B）像素，我们认为它的灰度值为 Gray = (R + G + B) / 3。

### 伽马校正
对于（R，G，B）像素，我们认为它的灰度值为：
<div align=center><img src="https://latex.codecogs.com/png.image?\inline&space;\large&space;\dpi{150}\bg{white}Gray&space;=&space;\sqrt[\gamma]{\frac{&space;R^{\gamma}&space;&plus;&space;(1.5&space;\times&space;G)^{\gamma}&space;&plus;&space;(0.6&space;\times&space;B)^{\gamma}&space;}{&space;1&space;&plus;&space;1.5^{\gamma}&space;&plus;&space;0.6^{\gamma}&space;}" title="https://latex.codecogs.com/png.image?\inline \large \dpi{150}\bg{white}Gray = \sqrt[\gamma]{\frac{ R^{\gamma} + (1.5 \times G)^{\gamma} + (0.6 \times B)^{\gamma} }{ 1 + 1.5^{\gamma} + 0.6^{\gamma} }" /></div>
其中 gamma 一般取 2.2 来符合物理上的功率理论。

### R、G、B 通道
分别提取像素的 R、G、B 通道作为其灰度值。

### 2x黑色填充
拓展图片的右下部分，并以黑色填充：

![](https://github.com/yiyaowen/BitmapViewer.Image/blob/main/test/result/code_page/gray_trans/lenna_2xBlack.bmp)

### 2x镜像填充
拓展图片的右下部分，并使用对称的像素填充：

![](https://github.com/yiyaowen/BitmapViewer.Image/blob/main/test/result/code_page/gray_trans/lenna_2xMirror.bmp)

### 2x复制填充
拓展图片的右下部分，并使用边界像素填充：

![](https://github.com/yiyaowen/BitmapViewer.Image/blob/main/test/result/code_page/gray_trans/lenna_2xCopy.bmp)