# Snipaste-RapidOCRonnx
Snipaste的Tesseract OCR中文能力一般，本项目仿照其命令行参数形式直改RapidOCR（调用PP的onnx模型）样例程序提高中文识别效果。</br>
</br>
Snipaste提供对Tesseract OCR引擎的命令行调用方式（首选项-输出-文字识别-OCR 引擎（选Tesseract），Tesseract开源也有中文训练后的模型文件，但识别效果确实难言。</br>
【思路】</br>
1、更改Tesseract的安装路径后，Snipaste提示预览的实际命令为：xx\tesseract.exe stdin stdout [其他用户参数]</br>
2、思考：寻找更优的OCR引擎，修改其识别程序：实现按Snipaste的默认传参顺序进行交互。</br>
</br>
【选型】</br>
Github中最终寻找到RapidOCR（基于PaddleOCR）</br>
[https://github.com/RapidAI/RapidOCR](https://github.com/RapidAI/RapidOCR)</br>
作者还贴心提供了采用onnxruntime推理框架的案例工程</br>
[https://github.com/RapidAI/RapidOcrOnnx](https://github.com/RapidAI/RapidOcrOnnx)</br>
以上就够用了！</br>
</br>
【站在巨人的肩上】</br>
按照[RapidOcrOnnx](https://github.com/RapidAI/RapidOcrOnnx)的提示，案例工程v1.2.3版本，基于：</br>
opencv 4.6.0 （相对好找，Windows下直接下载.exe安装包，不用自己编译）</br>
onnxruntime 1.12.1 （如果第一次搞，找到并下载比较麻烦）</br>
</br>
模型也采用案例工程的：</br>
RapidOcrOnnx/models</br>
    ├── ch_PP-OCRv3_det_infer.onnx</br>
    ├── ch_PP-OCRv3_rec_infer.onnx</br>
    ├── ch_ppocr_mobile_v2.0_cls_infer.onnx</br>
    └── ppocr_keys_v1.txt</br>
</br>
【项目结果】</br>
★为案例程序参数配置默认值——</br>
为 --models 参数设置默认值为".";</br>
为 --det 参数设置默认值为"ch_PP-OCRv3_det_infer.onnx"；</br>
为 --cls 参数设置默认值为"ch_ppocr_mobile_v2.0_cls_infer.onnx"；</br>
为 --rec 参数设置默认值为"ch_PP-OCRv3_rec_infer.onnx"；</br>
为 --keys 参数设置默认值为"ppocr_keys_v1.txt"；</br>

案例程序接受命令行：
RapidOcrOnnx.exe sdin sdout [其他用户参数]
sdin:标准输入数据流（图片的二进制数据），或着带路径的文件名；
sdout:标准输出（屏幕），只输出识别到的文字（案例程序原本会输出文字坐标等详细信息）；

【本项目用法】
RapidOcrOnnx.exe .\images\1.jpg stdout  #读取图片，输出文字
RapidOcrOnnx.exe .\images\1.jpg  #省略sdout。读取图片，输出文字坐标等详细信息（案例程序的默认输出模式）
RapidOcrOnnx.exe stdin stdout  #读取数据流，输出文字

补充：Windows下CMD进行测试从标准数据流读入
type .\images\1.jpg | RapidOcrOnnx.exe stdin stdout #可以测试从sdin读取信息

【Snipaste中用法】
（1）下载解压本项目到指定文件夹；
RapidOcrOnnx目录结构：
指定文件夹(如RapidOCRonnx)/
    ├── /models
        ├── ch_PP-OCRv3_det_infer.onnx
        ├── ch_PP-OCRv3_rec_infer.onnx
        ├── ch_ppocr_mobile_v2.0_cls_infer.onnx
        └── ppocr_keys_v1.txt
    ├── onnxruntime.dll
    ├── onnxruntime_providers_shared.dll
    ├── opencv_world481.dll
    └── RapidOcrOnnx.exe （v1.2.3.1）
（2）Snapaste设置：【首选项-输出-文字识别】设置页面
①OCR 引擎：选Tesseract
①可执行文件：在项目所在的文件夹里，找到RapidOcrOnnx.exe
③参数（非常重要！建议只按实际改xx）：--models "xx\RapidOCRonnx\models"
④预览（类似）：xx/RapidOCRonnx/RapidOcrOnnx.exe stdin stdout --models "xx\RapidOCRonnx\models"
齐活儿！

祝：使用愉快！星辰大海！
