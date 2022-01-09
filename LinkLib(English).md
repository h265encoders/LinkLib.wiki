Welcome to the LinkLib wiki!
**Content of this section**
- [LinkObject](#LinkObject)
- [Link](#Link)
- [Json](#Json)

<a name="LinkObject"></a>
# LinkObject
---
All modules of LinkLib are based on LinkObject, and the public interfaces are as follows:
```
    Bool setData(QVariantMap data);
    Const QVariantMap getData();
    Bool start();
    Bool start(QVariantMap data);
    Bool stop(bool block=false);
    Void destroy();
    QString name();
    LinkObject* linkA(LinkObject* dst);
    LinkObject* linkV(LinkObject* dst);
    LinkObject* unLinkA(LinkObject* dst);
    LinkObject* unLinkV(LinkObject* dst);
    QVariant invoke(QString func, QVariant value=QVariant());
```

The functions of each interface are as follows:

#### bool setData(QVariantMap data)
- **Description**: Set the parameters of the module.
- **data**: Module parameters, as detailed in the description of each module.
- **Return value**: Success - `true`; Fail - `false`.
- **Notes**: This interface is usually called before the module `start`. Most modules support hot updates, so module parameters can also be updated at any time after `start`. The internal parameters of the interface will automatically compare the input value with the current value. The input parameters without changed will not cause the module to update. Most of the parameters of the module have default values ​​and you don't need to specify the parameters.

#### const QVariantMap getData()
* **Description**: Get the parameters of the module.
* **Return value**: Module parameters.
* **Notes**: In addition to the parameters set by the user, the running status of some modules can be queried through this interface. The interface runs synchronously and needs to be called after `start`.

#### bool start()
- **Description**: Run the module.
- **Return value**: Success - `true`; Fail - `false`.
- **Notes**: This interface is an asynchronous interface. Returning `true` does not mean that the module works normally. The internal state of the module can be queried by `invoke` or `getData`.

#### bool start(QVariantMap data)
- **Description**: Run the module and set the module parameters.
- **Return value**: Success - `true`; Fail - `false`.
- **Notes**: LinkLib call `setData()` and then `start()`.

#### bool stop(bool block=false)
- **Description**: Stop the module.
- **block**: Whether to block operation.
- **Return value**: Success - `true`; Fail - `false`.
- **Notes**: This module runs asynchronously if `block` is `false`.

#### void destroy()
- **Description**: Destroy the module.
- **Notes**: After calling this interface, the module will automatically release all resources after the end of the message loop thread. Don't use `delete` to release the `LinkObject` object.

#### QString name()
- **Description**: Get the instance name.
- **Return value**: The name of the instance, which is assigned by the system or specified by the user when the `Link::create` method is called.

#### LinkObject\* linkA(LinkObject\* dst)
- **Description**: Connect audio data stream.
- **dst**: Connect to the target. After this operation,  the data flows from `this` to dst.
- **Return value**: dst for concatenation.
- **Notes**: The `linkA`, `linkV` and `start` interface are not required in fixed order. Normally we call `start` first, but for the Mux module (used to record files), we usually call `link` first and then call `start`.

#### LinkObject\* linkV(LinkObject\* dst)
- **Description**: Connect video data stream.
- **dst**: The connection target, the data flows from `this` to dst.
- **Return value**: dst for concatenation.
- **Notes**: Same as `LinkA`.

#### LinkObject\* unLinkA(LinkObject\* dst)
- **Description**: Disconnect audio data stream.
- **dst**: Target object. After this operation, the data stop flows from `this` to dst.
- **Return value**: dst.

#### LinkObject\* unLinkV(LinkObject\* dst)
- **Description**: Disconnect video data stream.
- **dst**: Target object. After this operation, the data stop flows from `this` to dst.
- **Return value**: dst.

#### QVariant invoke(QString func, QVariant value=QVariant())
- **Description**: Call the module internal method.
- **func**: method name, see the descriptions of each module.
- **value**:  The input parameters, you can leave it blank.
- **Return value**: The module method returns a value.
- **Notes**: This interface runs synchronously and needs to be called after `start`.

<a name="Link"></a>
# Link
---
The Link class is a static method class. It is LinkLib's important functions and helper functions.
```
    Static bool init(bool sys=true);
    Static LinkObject* create(QString className, QString name="");
    Static LinkObject* find(QString name);
    Static bool setConfig(QString path);
    Static QVariantMap getConfig();
    Static QVariant o2v(LinkObject *obj);
    Static LinkObject* v2o(QVariant var);
```
The descriptions of each function are as follows:

#### bool init(bool sys=true)
- **Description**: LinkLib initialization.
- **sys**: Whether to initialize the Hisilicon mpp system or not.
- **Return value**: Success - `true`; Fail - `false`.
- **Notes**: You must initialize the Hisilicon mpp system at the program begining. But if you have two or more processes that use LinkLib at the same time. You only need to initialize the Hisilicon mpp system at the first process. Don't initialize the Hisilicon mpp system at later started process. 

#### LinkObject\* create(QString className, QString name="")
- **Description**: Create a LinkLib module.
- **className**: module name.
- **name**: the instance name.
- **Return value**: Module instance pointer, return `NULL` when the module does not exist.
- **Notes**: When `name` is empty, the system will automatically use the instance name in the form of "module name_serial number". To ensure that the instance names do not conflict, when you specify the same name for both instances, theLinkLib will change the instance to "name_serial number" automatically. All module names prefix　with `Link`, so when calling this method, you can omit the Link prefix, such as the `LinkEncodeV` module, which only needs `Link::create("EncodeV")` when you create it.

#### LinkObject\* find(QString name)
- **Description**: Look for an instance of the specified name.
- **name**: the instance name.
- **Return value**: Returns the instance pointer or `NULL`.

#### bool setConfig(QString configFile)
- **Description**: Set the board configuration.
- **configFile**: The configuration file (include path).
- **Return value**: Success - `true`; Fail - `false`.
- **Notes**: It is usually not necessary to call this function. When the `init` function is called, the system will read the default board configuration file and save it in the corresponding file system.

#### QVariantMap getConfig()
- **Description**: Get the board configuration.
- **Return value**: Board configuration.

<a name="Json"></a>
# Json
---
The Json class is a static method class. It encapsulates the qt5 json function. It is more easier to use with LinkLib. The interfaces included are as follows:
```
    Static QString encode(QVariant data);
    Static QVariant decode(const QString &jsonStr);
    Static QVariant loadFile(QString path);
    Static bool saveFile(QVariant data, QString path);
```
The functions of each interface are as follows:

#### QString encode(QVariant data)
- **Description**: Encode `Qvariant` as a string in json format.
- **data**: json data.
- **Return value**: json string.

#### QVariant decode(const QString &jsonStr)
- **Description**: Decodes the json string into a `Qvariant` object.
- **jsonStr**: json string.
- **Return value**: json data.

#### QVariant loadFile(QString path)
- **Description**: Read the json file and decode it as a `Qvariant` object.
- **path**: json file path.
- **Return value**: json data.


#### bool saveFile(QVariant data, QString path)
- **Description**: Save json data to the specified file.
- **data**: json data.
- **path**: json file path.
- **Return value**: Success - `true`; Fail - `false`.