Voffice

git@172.16.66.6:heguangzhong/VofficeRepo.git

http://172.16.66.6



 2157  git tag　　//查看tag
 2158  git tag test_tag c809ddbf83939a89659e51dc2a5fe183af384233　　　　//在某个commit 上打tag
 2159  git tag
...
2169  git push origin test_tag　　　　//!!!本地tag推送到线上
...
2180  git tag -d test_tag　　　　　　　　//本地删除tag
2181  git push origin :refs/tags/test_tag　　　　//本地tag删除了，再执行该句，删除线上tag


pod lib create VOJSONModel --template-url=https://github.com/CocoaPods/pod-template.git