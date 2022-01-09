LinkSDK is a rapid development tool based on the HiSilicon platform. It is dedicated to reducing the development threshold of embedded audio and video products, shortening the product development cycle, enhancing product scalability and flexibility, and improving product stability. The design of LinkSDK is inspired by Gstreamer. Just connect the modules and modules one by one according to the business process, only need to configure a few parameters of each module. Even the software developers without embedded development experience, even the web front-end developers, can use LinkSDK to develop stable audio and video products. The LinkSDK contains the following sections:

LinkLib is the core runtime library of LinkSDK. Based on Qt development, it is adapted to a variety of HiSilicon solutions, including a large number of drivers for common peripheral chips. In addition to the basic audio and video input and output encoding and decoding modules, it also includes streaming media transmission, multi-format recording, multi-screen navigation, image optimization, special effects overlay, beauty, audio noise reduction and so on. C++ programmers can develop products directly based on this, LinkLib supports inheritance extensions, providing maximum development flexibility while greatly reducing the amount of code developed. Taking the most basic video capture and encoding function as an example, using the HiSilicon original SDK requires more than 3000 lines of code, and the code using LinkLib is as follows:

```
    Link::init();

    LinkObject *vi=Link::create("InputVi"); 
    QVariantMap dataVi;
    dataVi["interface"]="HDMI-A";
    vi->start(dataVi);

    LinkObject *encv=Link::create("EncodeV");
    encv->start();

     vi->l_inkV(encv);
```

In the development process, the developer does not need to know the driving principle and the resource configuration of the board. In the above example, we only need to specify the video to input from the first interface and connect with the encoding module. Of course, you can also configure the parameters of the module to meet different needs in the actual situation. You can learn by [Quick Start] and read the documentation of each module in detail.

LinkLib internally includes thread pool management, which automatically allocates the running thread of the module according to functions and collaboration.
