## blade统一构建系统，like： GNU make，目标是降低开发人员学习和使用构建工具的门槛，是构建简单化、规则化。
1. 源代码树
 * BLADE_ROOT (只需要touch BLADE_ROOT即可，不需要写任何东西，使blade能找到根目录)
 * common
 * thirdparty
 * ...
 * your_project_name(proj)

2. BUILD 构建描述文件(library,test,binary)
  ```
   cc_library(
      name = 'utubi_id_proxy',
      srcs = [
        'utubi_id_proxy.cc',
       ],
       deps = [
         ':base_proxy',
          '//common/rpc:ckv_client',
        ],
     )
     cc_test(
         name = 'utubi_id_proxy_test',
         srcs = [
            'utubi_id_proxy_test.cc',
         ],
          deps = [
             ':utubi_id_proxy',
          ],
       )
      cc_binary(
           name = ""
           srcs = 
           deps =
       )
3.  构建命令
 blade [action] [options] [targets]
 action: build,test,clean,query,run
         blade [action] --help
 targets: path:name 表示path中的某个target
          path 表示path中的所有targets
          path/... 表示path中所有targets，并递归包括所有子目录
          :name 表示当前目录下的某个target 
 ``` 
  blade build common/base/string:string
 ```


 


