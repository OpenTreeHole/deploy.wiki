本项目采用 ElasticSearch 作为全文搜索引擎，以下操作已制作入 shi2002/elasticsearch_ik 镜像：

1. 禁用权限验证：编辑 treehole_search_config 卷下的 elasticsearch.yml 文件，添加一行 `xpack.security.enabled: false`
2. 安装 ik 中文分词库：进入 search 容器，执行命令
```shell
cd /usr/share/elasticsearch/plugins
elasticsearch-plugin install https://github.com/medcl/elasticsearch-analysis-ik/releases/download/v8.0.0/elasticsearch-analysis-ik-8.0.0.zip
```