1、cd 到工程目录下 创建xxx.podspec文件  xxx为工程名

$ pod spec create xxx   //xxx为工程名

出现上图log后 podspec文件创建完成
$ pod spec create PodTestLibrary git@coding.net:wtlucky/podTestLibrary.git //创建podspec

2、修改xxx.podspec文件内容 

$ vi xxx.podspec

s.name  pods名称

s.version 版本号  此版本号需要与github中tag的内容一致

s.summary 简短说明

s.homepage github工程的链接地址

s.source  github工程的地址追加.git   

查看完整参数 http://guides.cocoapods.org/syntax/podspec.html

创建完成后再github中创建相应的tag

之后验证 xxx.podspec文件是否有效

$ pod  spec lint


如果未验证通过 出现错误或警告  根据错误提示进行修改 xxx.podspec文件即可

3、注册cocoapods维护者信息

$ pod trunk me 查看自己的注册信息

如果没有注册过,输入下面的命令 并根据命令进行注册

$ pod trunk register xxx@xxx.com  'name' 

注册之后邮箱会收到一封确认邮件,点击验证

如果多人维护pod 可以添加其他维护者

$ pod trunk add-owner name xxx@xxx.com

4、上传pod 

cd 到工程目录下

$ pod trunk push

$ pod search xxx 进行查询了

如果查找不到：rm ~/Library/Caches/CocoaPods/search_index.json， 先删除缓存的search数据表

master repo:https://github.com/CocoaPods/Specs
上传到私有仓库
$ pod repo push NCKSpecs NCKFoundation.podspec --allow-warnings

针对依赖了静态库的spec，检测时：
pod spec lint --allow-warnings --use-libraries
pod lib lint —use-libraries