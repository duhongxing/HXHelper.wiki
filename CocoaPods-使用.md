
1. 卸载
> $sudo gem uninstall cocoapods 
2. 查看本地安装过的cocoapods相关东西
> $sudo list --local | grep cocoapods
###### 显示如下:
cocoapods (1.0.1)

cocoapods-core (1.0.1)

cocoapods-deintegrate (1.0.1)

cocoapods-downloader (1.1.1)

cocoapods-plugins (1.0.0)

cocoapods-search (1.0.0)

cocoapods-stats (1.0.0)

cocoapods-trunk (1.0.0)

cocoapods-try (1.1.0)
使用命令逐个删除
> $sudo gem  uninstall cocoapods-core
...
3. 安装RVM
> $ curl -L https://get.rvm.io | bash -s stable
载入RVM环境
> source ~/.rvm/scripts/rvm
检查是否安装正确
> $ rvm -v
4. 安装Ruby环境
先查询已安装的ruby
> rvm list
卸载一个已安装的版本
> $ rvm remove 1.9.2
列出已知的ruby 版本
> $ rvm list known
可以选择现有的rvm版本来进行安装（下面以rvm 2.3.0版本的安装为例）
> $ rvm install 2.3.0
设置Ruby版本
RVM 装好以后，需要执行下面的命令将指定版本的 Ruby 设置为系统默认版本
> $ rvm 2.3.0 --default

同样，也可以用其他版本号，前提是你有用 rvm install 安装过那个版本
这个时候你可以测试是否正确
> $ ruby -v
安装 coocapods

1.检查是否安装过 cocoapods。

$ pod

//pod : command not found，没有安装过，需要安装。
//否则就是已经安装过了。

2.如果安装过了查看一下版本
$ pod —version

//1.0.1
//如果不是，证明你版本比较低，需要重新安装。

—————————————————安装——————————————————————

1.检查 ruby 源是否是 ruby-china，不是就切换。

//查看当前 ruby 的源
$ gem sources -l

//移除被墙的。
$ gem sources --remove https://rubygems.org/

//添加 ruby-china 的。
$ gem sources -a https://gems.ruby-china.org

//查看添加成功没有。
$ gem sources -l

2.升级 gem 为最新版本。

$ sudo gem update --system

//可能需要输入密码：
//漫长的等待，和网速有关。

3.下载 cocoapods。

$ sudo gem install cocoapods

4.执行 sudo 命令需要输入密码，电脑的开机密码，输入的密码是看不到的，直接输入，输入完回车即可。

//漫长的等待，和网速有关。

5.安装 cocoapods。

$ sudo gem install cocoapods

//漫长的等待，和网速有关。

使用

1.新建工程，在终端中进入工程的根目录。

$ cd空格，把工程的根目录拖进来，回车。

检查用户名前的字符串是否是程序根目录的文件夹名。

2.创建 Podfile 文件。使用的第三方库的配置文件。

//注意大小写。
$ touch Podfile

3.打开 Podfile 等待编辑。

$ open -e Podfile

4.写入

platform :ios, '8.0'

target '项目名称' do

//一会在这里添加需要的第三方库。

end

//8.0 是程序支持的最低系统版本。
//然后就可以换行配置我们需要使用的第三方库。

5.回到终端，使用 pod search 命令查询我们需要使用的第三方库是否支持 cocoapods。

$ pod search AFNetwork

复制 pod 'AFNetworking', '~> 3.0.4' 到 Podfile 文件中。

//AFNetworking，第三方库的名称。3.0.4 第三方库的版本。

6.重复粘贴所有需要使用的第三方库，保存并退出 Podfile 文件。

7.执行 pod install 命令安装第三方库。

$ pod install

8.耐心等待，直到出现 [!] Please close any current Xcode sessions and use Test111.xcworkspace for this project from now on. 或者错误信息。

9.使用 .xcworkspace 文件打开工程。使用 #import <> 导入头文件，使用第三方库。

//升级cocoapods 版本
sudo gem install -n /usr/local/bin cocoapods --pre //最新版本

sudo gem install -n /usr/local/bin cocoapods -v (版本号) //指定安装 cocoapods的版本