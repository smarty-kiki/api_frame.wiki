确保机器上安装了 docker-engine

执行以下脚本快速启动环境：  
sh project/tool/start_dev_server.sh

注：为了开发方便映射了 80 和 3306 端口，所以启动脚本时需要 root 权限，若不允许使用 80 可以手动修改脚本更换端口