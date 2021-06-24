這頁是 音電可死

* 如果要換別的 wiki, 參閱 [Personal wiki](https://en.wikipedia.org/wiki/Personal_wiki)
或 [wifi software](https://en.wikipedia.org/wiki/List_of_wiki_software)

# Markdown
<https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet>

***
# Alexa
[用 curl 與 Alexa 對話](https://github.com/gravesjohnr/AlexaNotificationCurl)

***
# Yocto

參閱

### Yi-Jyun 的學習心得
[yocto 概念](http://yi-jyun.blogspot.com/2018/02/yocto-1.html)

有下列指令
```command
bitbake [recipename/target recipe:do_task ...]
bitbake [recipename/target recipe:do_task ...] -c [cmd]
bitbake -s
bitbake -e [recipename/target recipe:do_task ...]
```
[撰寫 recipe](http://yi-jyun.blogspot.com/2018/02/yocto-2-recipe.html)



### [Yocto 實用技巧](https://www.kancloud.cn/digest/yocto)

蠻多樣的


### [BitBake 实用指南](http://sunyongfeng.com/201610/programmer/yocto/Bitbake_practical_guide)
以 bitbake 的角度介紹 recipe 跟 layer

其總結:
* BitBake 是一个执行 python 和 shell 脚本的引擎；
* 常见的 BitBake 工程设计与一些默认文件的位置；
* BitBake 使用的 5 种文件类型（.bb，.bbclass，.bbappend，.conf 和 include 文件）；
* BitBake 函数和 task，说明如何组织、分组和调用它们；
* BitBake 变量及其基本使用方法 。