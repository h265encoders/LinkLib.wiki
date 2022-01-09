## Data Interface Table Description
---
 Interface | valid | type | multiple connections
:--: | :--: | :--: | :--:
 **Audio In** | :fa-times: | - | -
 **Video In** | :fa-times: | - | -
 **Audio Out** | :fa-times: | - | -
 **Video Out** | :fa-check: | VPSS | :fa-check:

> "Audio In" in the above table indicates that the module can receive audio data of other modules, that is, it can be used as `B` in `A->LinkA(B)`.
And so on, "Video Out" means that the module can output video data to other modules, which can be used as `A` in `A->LinkV(B)`.

> Multiple connections indicate whether the module supports receiving data from multiple other modules at the same time, or simultaneously output multiple copies of data to multiple other modules.
For example, the above table is referenced from the LinkInputVi module, where the "Video Out" interface can be multi-connected, the module can support the following operations.
```
    LinkObject *vi=Link::create("InputVi");
    LinkObject *enc1=Link::create("EncodeV");
    LinkObject *enc2=Link::create("EncodeV");
    Vi->linkV(enc1);
    Vi->linkV(enc2);
```

## Module Common Parameters
---
 Parameters | Type | Default | Description | Hot Update 
 -- | :--: | -- | -- | :--:
 **memSize** | Int | 0 | Buffer size in bytes | :fa-times: 
 **bufLenA** | Int | 20 | Audio Buffer Queue Length | :fa-check:
 **bufLenV** | Int | 20 | Video Buffer Queue Length | :fa-check:

## Module Method
---
Module methods are called by the `LinkObject::invoke` method

## Module Events
---
The module event is implemented by the connection signal `LinkObject::newEvent(QString type, QVariant msg)`, where `type` is the event type and `msg` is the carrying message.