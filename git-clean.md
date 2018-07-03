##cocoapods私有库push .podspec文件操作时the repo ... is not clean解决方法

报错,the repo xxx is not clean，于是cd 到xxx目录下，
$ git status
提示有大量的untracked files，感觉这些文件都是untracked的一些临时文件,因为里面有很多是我之前已经删除的,于是做清理操作
$ git clean [参数] //-n 显示将要删除的文件和目录 -f 删除文件 -df 删除文件和目录
之后就push成功了，但这是不是正确的解决方法，还有待商榷。

eg:
 cd ~/.cocoapods/repos/VofficeRepo，
 git clean -f

###较好的解决方案：
$ pod repo update MyRepo