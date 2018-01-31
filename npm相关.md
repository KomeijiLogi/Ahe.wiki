
# 删除文件夹
想删除node_modules文件夹，重新安装依赖，以前傻乎乎的给文件夹设置管理员权限，然后手动删除，今天删除的时候老是提示管理员未取到授权，
于是google一下，npm中可以通过rimraf来删除文件夹，无论该文件夹是否为空，当然前提是全局安装了rimraf

***


  npm install rimraf -g        --全局安装rimraf    
***

  rimraf node_modules          --执行删除node_modules

