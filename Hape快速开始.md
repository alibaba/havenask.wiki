# 初始化集群
* 下载hape工具并安装依赖

```
git clone -b release/havenask-0.3 git@github.com:alibaba/havenask.git
cd havenask/hape
## hape工具python三方依赖
cd hape_depends
tar -xzvf hape_depends.tgz
```

# 集群物理机环境准备
* 集群物理机需要做以下准备
    * hape tool所在机器:
        * 安装了python 2.7，并将python 2.7置为默认python（推荐使用conda或者virtualenv管理）
        * 确保能够ssh免密联通worker，可以使用ssh-copy-id指令实现。如果init子命令的iplist中包含admin机器，那么还需要admin对自己执行ssh-copy-id打通
    * hape worker机器: 
        * 确保集群中每一个机器上都有与主控机执行命令时相同的账号以及账号对应的home目录
        * 确保每一个机器上安装了docker，且使用上述账号执行docker命令时无需sudo
        * 确保每一台机器上安装了linux rsync指令
        * 根据hape config下的roles下的<role>_plan.json里面的image，确保每一台机器上都已经docker pull了该image

# 生成集群目标
* 用init子命令初始化集群配置，格式见hape cmd子命令，根据情况填写参数并执行命令。支持使用单台或多台物理机部署分布式
* 执行以上指令后会在conf/generated/\<domain_name\>上生成一份配置，由以下两部分组成
    * havenask集群配置：\<domain_name\>_biz_config 
    * hape配置：\<domain_name\>_hape_config，这个配置的路径是后面的子命令频繁要用的
* （可选）根据自己的业务需求调整biz_config，如何修改配置请参考[配置问天引擎](https://github.com/alibaba/havenask/wiki/%E9%85%8D%E7%BD%AE%E9%97%AE%E5%A4%A9%E5%BC%95%E6%93%8E)。
* （可选）根据具体情况可以调整hape配置。具体含义见《hape cmd配置文件》的hape配置一节

* 检查集群
可以用下文中的子命令check来检测
    * 如果提示docker有问题，尝试执行sudo chmod 666 /var/run/docker.sock

```
python bin/hape_cmd.py check --config conf/generated/<domain-name>/<domain-name>_hape_config
```


# 启动集群
* 执行以下指令后，用户目标会被保存，并在后台被admin domain daemon被异步执行。由于是异步执行，因此一般每条运维指令都要等待一定时间

```
python bin/hape_cmd.py start  --role all --config conf/generated/<domain-name>/<domain-name>_hape_config
## 可以通过以下指令确认admin domain daemon已经被启动了
ps -aux | grep domain_daemon
```

# 查看集群状态
* 执行gs子命令查看集群状态，参数使用见，支持在单台物理机上跑多个worker容器，也支持多台物理机跑多个容器 hape cmd子命令
python bin/hape_cmd.py gs  --role all --config conf/generated/<domain-name>/<domain-name>_hape_config
* 状态格式参考 hape cmd集群状态与目标
* 集群状态的组织格式为role到worker的映射，worker名字的格式为\<worker-name-prefix\>-\<domain-name\>-\<role-name\>-\<replica-id\>-\<partition-id\>-\<partition-from\>.\<partition-to\>，例如

```
{
    "searcher": {
        "havenask-order-searcher-0-0-0.32767": {
            "status": "preparing"
        }, 
        "havenask-order-searcher-0-1-32768.65535": {
            "status": "preparing"
        }
    }, 
    "qrs": {
        "havenask-order-qrs-0-0-0.65535": {
            "status": "preparing"
        }
    }, 
    "bs": {
        "havenask-order-index_in1-0-0-0.65535": {
            "status": "preparing"
        }, 
        "havenask-order-index_in0-0-1-32768.65535": {
            "status": "preparing"
        }, 
        "havenask-order-index_in0-0-0-0.32767": {
            "status": "preparing"
        }, 
        "havenask-order-index_in2-0-0-0.32767": {
            "status": "preparing"
        }, 
        "havenask-order-index_in2-0-1-32768.65535": {
            "status": "preparing"
        }
    }
}
```

* 在执行start之后一般一开始集群状态为preparing，表示正在装包和分发目标。之后status会转为starting，表示正在启动或等待依赖（配置、索引、订阅信息）。最后status转为finished（bs）和running（searcher&qrs）。qrs状态转为runnning即表示已经成功启动一个集群，可以执行查询命令

# 集群查询
* 执行以下指令进行sql查询。qrs-http-port可以用前文的gs子命令查看

```
python hape/utils/curl_http.py <qrs-ip>:<qrs-http-port> "select * from <index-name>"
```

# 实时写入
* 调用以下指令先往某张表中写入kafaka实时消息，然后再对qrs查询该表，可以发现多了一条id为99的数据
* 参数含义
    * rt_address 实时消息队列地址
    * rt_topicname 实时消息的topic
    * rt_partcnt 实时消息topic的分片数
    * doc_path 写入文档地址
    * pk_field 写入文档的主键

```
python hape/utils/kafaka_producer.py  --rt_address <kafka-address> --rt_topicname <topic-of-index> --rt_partcnt <kafka-topic-partition-count> --doc_path ../../conf/templates/rt_data/test.data --pk_field id

python hape/utils/curl_http.py <qrs-ip>:<qrs-http-port> "select * from <index-name>"
```