# Create project
---

It is recommended that you use the virtual machine environment provided by LinkPi to develop, refer to [Virtual Machine Usage Instructions] (http://).

Create a new Qt project, select the corresponding version of Kit, take the 3531A as an example, and the cross toolchain is v300, so choose Qt Kit H3.
![New Project](https://gitee.com/uploads/images/2018/0409/091156_87491776_1759637.png "Screenshot.png")

Add the following code to the .pro file
```
Chip = HI3531A
Include(/home/zc/LinkLib/Link.pri)
```
Which `chip` is the model number on the core board of your development platform

# Write code
---

In the sample code of [[Overview]] (https://gitee.com/LinkPi/LinkLib/wikis/Overview?parent=LinkLib), we implemented basic video encoding. Now we change to caputure audio and video simultaneously, then encode, and finally push the stream to network. The code is as follows:
```
#include <QCoreApplication>
#include "Link.h"
Int main(int argc, char *argv[])
{
    QCoreApplication a(argc, argv);
    Link::init();

    LinkObject *vi=Link::create("InputVi");
    QVariantMap dataVi;
    dataVi["interface"]="HDMI-A";
    Vi->start(dataVi);

    LinkObject *ai=Link::create("InputAi");
    QVariantMap dataAi;
    dataAi["interface"]="HDMI-A";
    Ai->start(dataAi);

    LinkObject *encv=Link::create("EncodeV");
    QVariantMap dataEncV;
    dataEncV["codec"]="h264";
    dataEncV["bitrate"]=2000;
    dataEncV["width"]=1280;
    dataEncV["height"]=720;
    Encv->start(dataEncV);

    LinkObject *enca=Link::create("EncodeA");
    QVariantMap dataEncA;
    dataEncA["codec"]="aac";
    dataEncA["bitrate"]=128000;
    dataEncA["samplerate"]=48000;;
    Enca->start(dataEncA);

    LinkObject *mux=Link::create("Mux");
    QVariantMap dataMux;
    dataMux["path"]="rtmp://127.0.0.1/live/test";
    Mux->start(dataMux);

    Vi->linkV(encv)->linkV(mux);
    Ai->linkA(enca)->linkA(mux);

    Return a.exec();
}

```

The example is divided into the following steps:
Initialize
```
    Link::init();
```
2. Create an instance, such as
```
    LinkObject *vi=Link::create("InputVi");
```
3. Set the parameters and run the instance, such as
```
    QVariantMap dataVi;
    dataVi["interface"]="HDMI-A";
    Vi->start(dataVi);
```
Of course, you can also split it into two steps to write, for example
```
    QVariantMap dataVi;
    dataVi["interface"]="HDMI-A";
    Vi->setData(dataVi);
    Vi->start();
```
4. Connect the data stream, such as
```
    Vi->linkV(encv)->linkV(mux);
```

# Advanced
---
 **LinkLib** In addition to the modules included internally, you can also create your own modules by inheriting the derivation, refer to [Demo:DIY](https://gitee.com/LinkPi/Demo/tree/master/DIY).

 **LinkSDK** is easy way to solve underlying problem. The upper business logic is still the most important part of a product, therefore, in addition to reading this document in detail, in order to use the maximum ability of LinkLib, you need to learn Qt development more deeply, with powerfull Qt, you can build stable products quickly and easily.