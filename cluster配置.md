# cluster配置

cluster配置中同时包含在线部分 (ha3) 配置和离线 (build_service) 两部分配置；

离线配置中包含了对builder和merger的各种配置，与build_service的builder和merger相关的cluster 配置主要有：
- build_option_config，索引排序相关配置。
- offline_index_config，build相关配置，缺省merge配置。定期 merge 及全量 merge 策略配置，截断配置。
- swift_config，processed doc swift 配置，以及 builder 的 swift reader 配置。
- cluster_config, cluster相关配置。
- slow_node_detect_config, 针对cluster级别的慢节点检测配置

一个完整的cluster配置文件in0_cluster.json如下所示：
```
{
    "build_option_config" : {
        "async_build" : true,
        "async_queue_size" : 1000,
        "document_filter" : true,
        "max_recover_time" : 30,
        "sort_build" : true,
        "sort_descriptions" : [
            {
                "sort_field" : "hits",
                "sort_pattern" : "asc"
            }
        ],
        "sort_queue_mem" : 4096,
        "sort_queue_size" : 10000000
    },
    "cluster_config" : {
        "builder_rule_config" : {
            "batch_mode" : false,
            "build_parallel_num" : 1,
            "merge_parallel_num" : 1,
            "partition_count" : 1
        },
        "cluster_name" : "in0",
        "hash_mode" : {
            "hash_field" : "id",
            "hash_function" : "HASH"
        },
        "table_name" : "in0"
    },
    "offline_index_config" : {
        "build_config" : {
            "build_total_memory" : 5120,
            "keep_version_count" : 40
        }
    },
    "swift_config" : {
        "reader_config" : "oneRequestReadCount=1000;readBufferSize=50000;decompress=true",
        "topic" : {
            "obsolete_file_interval" : 24,
            "partition_count" : 1,
            "partition_limit" : 3,
            "partition_max_buffer_size" : 2048,
            "partition_min_buffer_size" : 128,
            "partition_resource" : 1,
            "reserved_file_count" : 10
        },
        "writer_config" : "functionChain=hashId2partId;compressMsg=true;mode=async|safe;maxBufferSize=2147483648;oneRequestSendByteCount=1048576;maxKeepInBufferTime=100000"
    }
}
```