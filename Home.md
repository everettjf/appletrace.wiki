Welcome to the AppleTrace wiki!

# FAQ

1. 没有生成appletracedata文件夹？

（1）拖入appletrace.xcodeproj后，按照下图检查

![image](http://everettjf.com/media/15060104195090.jpg)

（2）仅支持arm64真机。

（3）需要关闭bitcode（包括主工程）

2. 编译错误？

仅支持arm64真机

3. trace.json 的格式

https://docs.google.com/document/d/1CvAClvFfyA5R-PhYUmn5OOQtYMH4h6I0nSsKchNAySU/preview

4. hook objc_msgSend 仅支持调试器下

由于HookZz框架原因。HookZz未来版本会修改掉。

5. 启动闪退

去掉 Main Thread Checker。