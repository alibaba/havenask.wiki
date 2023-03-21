# 集群状态查看
* 想要查看集群运行状态，有两种方式，一种是在集群工作目录查看日志文件、状态文件（见[Hape工作目录与日志
]（https://github.com/alibaba/havenask/wiki/Hape%E5%B7%A5%E4%BD%9C%E7%9B%AE%E5%BD%95%E4%B8%8E%E6%97%A5%E5%BF%97），一种是调用gs和gt子命令

# gs子命令结果格式（heartbeat）
以下字段并非一开始就有，而是随着集群逐步启动而产生
* status：表示集群状态，在线和离线worker不一样
    * 在线： preparing（准备环境中），starting（启动中），running（成功启动）
    * 离线：preparing（准备环境中），starting（启动中），building（构建索引中)，finished（表示全量完成）
* ipaddr：worker部署的机器
* last-heartbeat-timestamp 表示心跳时间戳，如果引擎启动成功后长期不更新心跳，说明daemon或者引擎进程有异常
* config_path表示引擎运行所依赖的biz配置
* local_config_path 表示引擎依赖的biz配置下载的本地路径，与config_path表示的远端路径相对应
* bs特有字段：
    * index_name 索引名称
    * index_path 索引路径
* qrs特有字段：
    * qrs_http_port qrs查询端口
* searcher特有字段：
    * index_info 表示当前searcher已经加载的索引，index_info的格式为index_name到index_path的映射
* gs命令在--level detail选项下的特有字段：
    * starter：表示拉起引擎的脚本命令

# gt子命令结果格式（final-target）
* plan：和hape cmd集群状态与目标中的<role>_plan.json基本一致
* ipaddr：表示该worker分派到哪个宿主机
* host_init：宿主机初始化相关
* user_cmd：记录了最近执行的一条命令
* last-user-target-timestamp：最近执行的一条命令的时间

