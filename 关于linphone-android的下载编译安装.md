# 关于linphone的编译和安装
voip的客户端实在不少，zipper, xlite，linphone等。。，其中linphone算是个老牌的voip客户端了，功能非常庞大，但是也带来了它的庞大的‘体积‘这个弊端，源代码下载下来要有1.3个G左右(最新版), 比服务器(例如freeswitch)都大，编译好后甚至达到3.3G(说实话，个人觉得它太臃肿了，成了它最大的缺点)，好了，言归正传，本文简单讲下linphone-android的编译(linphone-desktop, linphone-iphone等编译相对简单，最复杂的就是linphone-android, 所以这里以android客户端的编译为例)：
1. 下载：个人建议不要从官方git下载(git://git.linphone.org/linphone-android.git --recursive)，笔者就在这个坑里浪费了不少时间，一个是速度很慢，然后个吧小时后看似下载完毕了，没有报错，其实某些模块没有下载成功，然后编译中间的错误信息也看不出来问题所在。
建议下载地址： 2017年09月27日网页链接，笔者验证过下载比官网快很多(和官网同步是最新版本).
2. readme: 下载完毕，打开linphone-android/README.md，里面有编译要求:
2.1 安装android sdk (可以是最新的版本，但必须包括api 25.2.3)
2.2 在你的bashrc文件里(根据你的shell不同名字可能不同)添加
   export ANDROID_HOME=/Users/zhangsan/Library/Android/sdk (**填写你的实际sdk路径, 下同**)
   export PATH=$ANDROID_HOME/platform-tools:$ANDROID_HOME/tools:$PATH
2.3 下载android ndk(版本必须是r11c或者r13b), 然后添加
   export ANDROID_NDK=/Users/lifeng/Library/Android/sdk/android-ndk-r13b
   export PATH=$ANDROID_NDK:$PATH
2.4 按照README.md里的3，4，5，6步骤下载依赖，配置，编译，安装

注：如果前面严格按照文章一步步来，编译中间出现了错误，建议删除下载的linphone-android目录,重新git clone(这一点github很好，速度很快)。
