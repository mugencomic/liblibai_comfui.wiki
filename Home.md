目前liblib客户端的pytorch和cuda版本都是比较旧的，这导致很多加速类插件、wan视频插件无法安装。以此法升级环境后，50系显卡也可以使用。也能支持Sage-Attention加速、wan视频生成。

在折腾客户端之前，如果之前已经用了一段时间，最好备份（LiblibAI-workspace\comfyui-deploy-win\），方便把以前的图库、工作流转移出来。应该然后尽量配好环境变量。环境相关可以[参考视频操作](https://www.bilibili.com/video/BV1heXUYbEbt)

* Nvidia驱动，目前pytorch预编译版本最高对应到cuda12.8，驱动向下兼容理论可以安装最新的，但不能比所选的pytorch对应的低。

* Visual Studio，2022，2019应该都不要紧，点C++桌面开发，勾选到CMAKE以及win11、win10的SDK。这个需要手动配置环境变量。当python环境涉及编译时会需要用到。

* [Cuda Toolkit](https://developer.nvidia.com/cuda-toolkit-archive)，安装好自动配置环境变量，版本对应Nvidia驱动。安装时可以去掉VS、声卡等组件因为之前已经装好了。

* Python，只使用comfyui windows portable（便携版，也叫standalone）的话其实没必要特地去装。

lib客户端带的python版本为3.12.7，后续如果升级python版本则可能导致一系列兼容性变化。

1. **升级torch版本** 

于 [pytorch官网](https://pytorch.org/)查看目前支持的cuda版本，目前选择2.7正式版，对应cuda12.8。与此同时将xformers一同编译。

在comfyui的python文件夹 `LiblibAI-workspace\comfyui-deploy-win\python_embeded`  下，右键“在终端中打开”或在资源管理器地址栏中输入“cmd”呼出终端。 复制黏贴代码 
> python.exe -m pip install -U xformers torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128 

2. **安装triton-windows与SageAttention**

[参考一：triton github地址](https://github.com/woct0rdho/triton-windows)
triton最容易出问题需要仔细看。

首先补充运行库，如果电脑里有安装同样版本的python，可以从python文件夹里借用复制到上述虚拟环境文件夹里。也可以按照triton教的，从[它提供的地址](https://github.com/woct0rdho/triton-windows/releases/download/v3.0.0-windows.post1/python_3.12.7_include_libs.zip)下载，解压到 `LiblibAI-workspace\comfyui-deploy-win\python_embeded`中，内容其实就是`include`和`libs`两个文件夹。

要用KJ工作流的wan节点，需要在虚拟环境中安装这两个包。同样在comfyui的python环境文件夹中呼出终端，依序安装triton-windows与SageAttention
其中注意sageattention不可以用普通的
`pip install sageattention `
方法安装，此法只能安装v1。目前已经到2.2版本，应该去 [官方github地址](https://github.com/woct0rdho/SageAttention/releases)
寻找对应python、pytorch、cuda版本下载轮子，然后安装（轮子文件下载后右键复制文件地址，代替下面第二条命令中的路径）

> python.exe -m pip install -U triton-windows 

> python.exe -m pip install D:\downloads\sageattention-2.2.0+cu128torch2.7.1-cp312-cp312-win_amd64.whl

轮子文件中，cu128代表cuda版本，torch2.7.0代表pytorch版本，cp312代表python版本。这在其他python相关依赖命名规范亦是如此。

据triton官方文档所说，30系对fp8_e4m3fn不支持加速，体现在运行wan2.1，如果载入fp8_e4m3fn剪枝会报错，切换成fp8_e5m2剪枝模型则通过。（像T5模型的量化没有运用加速因此不影响）。在flux等工作流unet加载器可以选择剪枝类型默认，可以看到控制台是切回30系支持的bf16。

3. **重装bitsandbytes**

lib端带的bitsandbytes版本太低，不支持triton与cuda12.8，重装

> python.exe -m pip uninstall bitsandbytes

> python.exe -m pip install "bitsandbytes>=0.46.0"

4. **在客户端内添加加速选项**

这一步并非必要，在工作流中可以加入[KJNOTES](https://github.com/kijai/ComfyUI-KJNodes)的Patch Sage Attention KJ节点与模型加载器联结达到sage加速效果，KJ的wan模型加载节点也集成了该选项。

客户端默认只有3种加速选项而没有SageAttention选项，打开（LiblibAI-workspace\comfyui-deploy-win\ComfyUI）内的**comfyui_args**文件，此时你应该已安装VS，使用VS来编辑此JSON文件比较方便。将以下内容复制

`
,
        {
          "desc": "使用Sage-attention",
          "value": "use-sage-attention"
        }
`
，粘贴至`   {
     "desc": "使用pytorch 2.0",
     "value": "use-pytorch-cross-attention"
   }`
后面，保存。注意逗号，修改前建议备份。

5. **清除缓存（出错时才需要）**

根据triton官方文档的排错，如果出现`PY_SSIZE_T_CLEAN macro must be defined for '#' formats`报错，则需要清除以下路径的缓存。一般是安装过别的triton导致的，清除全部缓存基本要重来。

> C:\Users\你的用户名\\.triton\cache\

> C:\Users\你的用户名\AppData\Local\Temp\torchinductor_你的用户名\

6. **添加模型链接**

以此法升级过后，模型链接会失效，需要手动在（LiblibAI-workspace\comfyui-deploy-win\ComfyUI）内的**extra_model_paths**添加链接
