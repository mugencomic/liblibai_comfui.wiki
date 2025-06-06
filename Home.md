目前liblib客户端的pytorch和cuda版本都是比较旧的，这导致很多加速类插件、wan视频插件无法安装
在折腾客户端之前，应保证

1. 升级torch版本 

于 [pytorch官网](https://pytorch.org/)查看目前支持的cuda版本，目前选择2.7正式版，对应cuda12.8。与此同时将xformers一同编译。

在comfyui的python文件夹 `LiblibAI-workspace\comfyui-deploy-win\python_embeded`  下，右键“在终端中打开”或在资源管理器地址栏中输入“cmd”呼出终端。 复制黏贴代码 
> python.exe -m pip install -U xformers torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128 

跑完代码后，打开客户端启动检查是否成功启动xformers模块

2. 安装triton-windows与SageAttention 

[参考一：triton github地址](https://github.com/woct0rdho/triton-windows)
triton最容易出问题需要仔细看
要用KJ工作流的wan节点，需要在虚拟环境中安装这两个包。同样在comfyui的python环境文件夹中呼出终端，依序安装triton-windows与SageAttention
其中注意sageattention不可以用普通的
`pip install sageattention `
方法安装，此法只能安装v1。而应该去 [官方github地址](https://github.com/woct0rdho/SageAttention/releases)
寻找对应python、pytorch、cuda版本下载轮子，然后安装（轮子文件下载后右键复制文件地址，代替下面第二条命令中的路径）

>  python.exe -m pip install -U triton-windows 

> python.exe -m pip install D:\downloads\sageattention-2.1.1+cu128torch2.8.0-cp312-cp312-win_amd64.whl

“-m”参数保证在该虚拟环境内安装，否则是会用系统的python（如果你有安装）安装。 我在完成上述操作后，还遇到了bitsandbytes报错，这是因为刚才编译xformers和torch时，编译的是非GPU版本，不带GPU加速。单纯重装bitsandbytes无效。 权宜之计，找别的环境包（我会上传我用的到此项目中）里的bitsandbytes文件夹，放到我们的lib客户端内（LiblibAI-workspace/comfyui-deploy-win/python_embeded/Lib/site-packages/），不再报错。

3. 在客户端内添加加速选项 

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

4. 清除缓存

根据triton官方文档的排错，如果出现`PY_SSIZE_T_CLEAN macro must be defined for '#' formats`报错，则需要清除以下路径的缓存

> C:\Users\your username\\.triton\cache\

> C:\Users\your username\AppData\Local\Temp\torchinductor_<your username>\

