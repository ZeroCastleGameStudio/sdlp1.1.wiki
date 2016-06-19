# 开始使用Project Zero引擎
## 基本要求
<del>熟练掌握git和C++的拼写（震声</del>
熟悉使用git操作版本库
掌握基本的C++开发知识

## 开发环境
请使用至少支持C++11标准的编译环境。核心开发组推荐使用Visual Studio 2015。

## 第一次运行
1. 从[项目首页](https://github.com/ZeroCastleGameStudio/sdlp1.1)下载最新版本的代码，或者使用以下git命令clone版本库到本地：
```bash
    $ git clone https://github.com/ZeroCastleGameStudio/sdlp1.1.git
```
2. 从[这里](http://pan.baidu.com/s/1skRZu9Z)下载项目辅助文件3thlib.rar和data.rar。3thlib.rar中的文件解压到项目根目录下，data.rar暂时不动。此时项目根目录下面应该有一个3thlib文件夹，里面是项目的辅助头文件和运行库。
3. 使用Visual Studio打开项目，在sdlp1.1项目的属性设置中，将调试时的工作目录设为`$(OutputPath)`，即编译构建的输出目录。
4. 构建项目。接着找到构建输出目录（假设是使用Debug设置为x64平台构建程序，那么输出目录应该是项目根目录\x64\Debug），将前面的data.rar中的内容解压到这个目录下。此时输出目录下面应该有一个data文件夹，里面是程序运行时所需的资源文件。
5. 回到Visual Studio，点击开始运行！如果以上配置正确的话，应该会看到一个漂亮的界面和听到一首动人的音乐。

> 为什么要在Visual Studio中运行编译好的程序？
> 
> 如果程序运行出了偏差，它可以负责一下。
> 注意到大多数的程序第一次运行错误都是因为上述两个辅助文件的目录放置不当，请在运行前务必检查文件是否放置正确。如果确认文件放置正确而程序依然出错，请通过[issue](https://github.com/ZeroCastleGameStudio/sdlp1.1/issues)报告bug。

## 如何贡献代码
欢迎加入到Project Zero的开发中来！Project Zero的协作开发是基于GitHub的，因此在继续下面的步骤之前，你至少需要一个GitHub账号，以及基本的使用git操作版本库的知识。

1. 在GitHub上将主版本库（ZeroCastleGameStudio/sdlp1.1）Fork到你自己的账号下。
2. 将你自己的版本库clone到本地。
3. 在你自己的版本库上为所欲为，当然希望你做的主要是改进代码的工作。
4. 将修改push到GitHub你自己的版本库上。
5. 在主版本库的[Pull Request页面](https://github.com/ZeroCastleGameStudio/sdlp1.1/pulls)发起一个Pull Request，在标题中简明扼要地描述你所做的改进，在详细内容中详细描述你所做的改进和这样做的原因。（如果改进的起源是已经提出的issue，也请在标题和内容中进行引用，参见[GitHub Flavored Markdown指南](https://guides.github.com/features/mastering-markdown/#GitHub-flavored-markdown)。）
6. 等待核心开发组成员审核。审核通过之后你所做的改进就会被合并到主版本库中。

### 与主版本库同步
请在本地手动与主版本库进行同步。

1. 在你的本地库中添加主版本库的地址到远程版本库中，就像这样：
```bash
    $ git remote add upstream https://github.com/ZeroCastleGameStudio/sdlp1.1.git
```
2. 将主版本库拉取到本地
```bash
    $ git fetch upstream
```
3. 将主版本库中的更改合并到本地版本库，推荐使用--ff参数以避免引入merge commit
```bash
    $ git merge upstream/master --ff
```

> 为什么不推荐使用Github的Pull Request进行版本库同步？
> 
> GitHub上的Pull Request在合并的时候会引入merge commit。这些merge commit在你的更改被合并到主版本库的时候也会带过来。我们希望保持主版本库提交历史的干净，因此尽量不要引入merge commit。推荐在merge时候使用--ff参数也是这个道理，虽然我知道很多地方推荐使用--no-ff以始终引入merge commit来提示进行代码合并的历史，但是我相信协作开发时候大多数人并不需要关心其它人什么时候与主版本库进行的同步。

各位吃好喝好，玩的开心~

## End of File
AC在，爱一直在。

![Project Zero Logo from Adao](http://img1.nimingban.com/image/2016-06-19/57660b0ade266.png)