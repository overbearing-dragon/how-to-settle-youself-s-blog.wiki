Welcome to the how-to-settle-youself-s-blog wiki!
How to settle youself's blog 
fistly     you have to get a GitHub account.
secondly   download tow softwares ,git and nodejs .
Chinese:

第三   建立全局变量分别指向git的cmd目录和安装了Python27目录和nodejs目录
然后在cmd下执行npm install -g cnpm --registry=https://registry.npm.taobao.org命令
然后安装hexo 创建一个博客的根目录bolg
用cmd进入该根目录 执行cnpm install -g hexo-cli
然后初始化hexo  执行 hexo init 在执行cnmp install
子根目录下执行cnpm install hexo-deployer-git --save
用记事本打开config 设置配置文件
deploy:
  type: git
  repo: https://（github名）:（邮箱）@github.com/（GitHub名）/（你的博客名）.github.io
  branch: master 

然后在cmd用 hexo clean  再用  hexo g  再用   hexo  d







   
