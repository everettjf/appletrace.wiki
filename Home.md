Welcome to the AppleTrace wiki!

# 1. 没有生成appletracedata文件夹？

（1）拖入appletrace.xcodeproj后，按照下图检查

![image](https://everettjf.github.io/media/15060104195090.jpg)

（2）仅支持arm64真机。

（3）需要关闭bitcode（包括主工程）

# 2. 编译错误？

仅支持arm64真机

# 3. trace.json 的格式

https://docs.google.com/document/d/1CvAClvFfyA5R-PhYUmn5OOQtYMH4h6I0nSsKchNAySU/preview

# 4. hook objc_msgSend 是否依赖调试器？ 

(1) `stable`分支仅支持调试器下工作。

(2) `master`和[fishhook_only](https://github.com/everettjf/AppleTrace/tree/fishhook_only)分支可脱离调试器工作，甚至上线AppStore。但我仍然在断断续续的测试中，目前暂未发现问题。

# 5. 调试器下启动闪退

去掉 Main Thread Checker。