Jekyll是运行在Ruby平台上的程序，所以：
* 首先搭建Jekyll工作环境
* 然后安装Jekyll工具
* 全部安装成功后，使用Jekyll工具

### 搭建Jekyll工作环境
提前说明：下述步骤基于window10系统
  1. 安装 Ruby & Ruby Development Kit (下载网址：[http://rubyinstaller.org/downloads/](http://rubyinstaller.org/downloads/) )
  2. 切换到Devkit的安装目录下，然后执行 `ruby dk.rb init`，edit the generated config.yml file to include installed Rubies.(一般情况下，这个文件不需要修改，直接执行步骤3即可)
  3. `ruby dk.rb install`
  4. `gem sources --add http://gems.ruby-china.org/ --remove http://rubygems.org/`
  5. `gem install jekyll`
  6. `gem install bundler`

#### 注释
* dk.rb我认为是devkit ruby的缩写
* DevKit 是windows平台下编译和使用本地C/C++扩展包的工具。它就是用来模拟Linux平台下的make, gcc, sh来进行编译
* DevKit 与gem的安装和更新有关，也就是说dk.rb的初始化和安装与gem有关
* 修改gem下载源地址是为了避免出现SSL问题
* 安装bundler是为了运行jekyll，直接运行`jekyll`可能会报错，通过`bundle exec jekyll`正常执行
* 到此，环境已经搭建完成

### 创建网站目录和文件
确保username.github.io仓库中的目录结构和配置文件符合[Jekyll官方文档](http://jekyllrb.com/docs/structure/)的定义和要求。

### 运行Jekyll建站

当满足：
* 网站目录符合文档规范
* Gemfile配置文件完成

开始使用Jekyll：

1. `bundle install`
1. `bundle exec jekyll serve`