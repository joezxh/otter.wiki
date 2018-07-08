# otter 数据输出到 elasticsearch

## 开发过程

### 1.环境搭建：
1. 部署 elasticsearch：    
我使用的是elasticsearch 2.3.3,并安装使用kopf插件管理索引。
下载解压后，windows下启动bin\elasticsearch.bat.
访问 http://localhost:9200/ 返回欢迎信息表示成功
2. 部署kopf插件：    
访问 http://localhost:9200/_plugin/kopf/；
显示查看kopf管理es索引界面。   

### 2. 工程添加elasticsearch相关jar包依赖：    
```
                <!-- elasticsearch -->
		<dependency>
			<groupId>org.elasticsearch</groupId>
			<artifactId>elasticsearch</artifactId>
		</dependency>
		<dependency>
			<groupId>org.elasticsearch.plugin</groupId>
			<artifactId>shield</artifactId>
		</dependency>
		<dependency>
			<groupId>org.elasticsearch.plugin</groupId>
			<artifactId>delete-by-query</artifactId>
		</dependency>
```   

### 3. otter manager端配置和开发：    
1. 启动otter manager.   
2. 登录admin/admin 登录成功可能页面没有跳转，直接到 http://127.0.0.1:7010/channel_list.htm 访问；  
### 4. 数据源配置管理：
1. 进入数据源管理：
【配置管理】->【数据源配置】：
数据源信息列表，如图：

2. 添加数据源： 
点击【添加】按钮
配置参数。   
hosts为：localhost:9300|my-application|otter-test  
```
es 集群node 集合|集群名 | index 名
```
服务器集群的 node 集合，多个使用;间隔，类似：test74:9300;test75:9300;test76:9300||clustername||indexname 

这里使用字符串表示ealsticsearch连接参数，使用|间隔。   
点击【验证连接数据源】，验证成功。
点击保存后，数据源配置成功。   
如图：

3. 修改数据源配置：    
点击【修改】数据源页面，修改配置参数，点击【验证连接数据源】，验证成功。
点击保存后，数据源配置成功。 

4. 查看数据源：    
点击数据源，查看数据源信息。
### 5. 数据表配置：
使用 kopf 在 elasticsearch 的  索引库(例如otter-test)建立表结构与 mysql 对应的 type.
点击【配置管理】-->【数据表配置】-->【添加】，进入添加数据表页面：
【schmea name】：设置索引库名	
【table name】：设置索引中 type 名
【数据源】：选择刚才建立的 ealsticsearch 的es数据源；
【验证连接表】：显示连接成功。
修改：com.alibaba.otter.manager.biz.utils.DataSourceChecker.checkMap(String namespace, String name, Long dataSourceId) 
```
if (dbMediaSource.getType().isElasticSearch()){
            	Client client=dataSourceCreator.getClient(source);
            	String[] urls=StringUtils.split(dbMediaSource.getUrl(), "||");
            	TypesExistsResponse typeResp = client.admin().indices().prepareTypesExists(urls[2]).setTypes(name).execute().actionGet();
            	if (!typeResp.isExists()){
            		 return SELECT_FAIL;
            	}
            }
```
【查询 schema&表】：slect 成功显示schema.表名	
修改com.alibaba.otter.manager.biz.utils.DataSourceChecker.checkNamespaceTables(final String namespace, final String name, final Long dataSourceId)     
```
else if (dbMediaSource.getType().isElasticSearch()){
            	Client client=dataSourceCreator.getClient(source);
            	TypesExistsResponse typeResp = client.admin().indices().prepareTypesExists(namespace).setTypes(name).execute().actionGet();
            	if (!typeResp.isExists()){
            		 return TABLE_FAIL;
            	}else{
            		 matchSchemaTables.add(namespace + "." + name);
            	}
            }
```

### 6.canal 配置：
设置侦听的 mysql 的 canal 配置。
【配置管理】-->【canal 配置】-->【添加】
具体 canal 配置同原来 otter 配置一样，详细查看 otter 文档。
### 7.同步管理配置：
【同步管理配置】(https://github.com/alibaba/otter/wiki/Manager%E4%BD%BF%E7%94%A8%E4%BB%8B%E7%BB%8D)
【映射管理列表】-->【添加】-->选择 mysql 源数据表，elasticsearch 的为目标数据表；
【下一步】 列表源和目标数据表显示字段列表；
设置 elasticsearch type(表) 的主键，选择【主键】选项和主键的列，比如 id，选择down 箭头，选择该字段作为 elasticsearch type的 userinfo 的 docid,其它字段选择非主键。
目标数据表的选择全部字段。如图：

下一步，看到对应字段的列表，类似下图：
选择全部字段到下面，点击保存，完成字段映射。
同时，可以添加监控。
监控这里增加了最大延时事件和最小延时时间。
### 8.启动node,迁移数据：
    在同步管理的 channal 出，点击启动，mysql binlog 增量到 elasticsearch 正式开启使用。




