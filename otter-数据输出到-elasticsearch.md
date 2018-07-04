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
3. 配置管理->数据源配置：
【添加】后进入添加页面，该页面需要增加 ealsticsearch选项，修改：/manager.deployer/src/main/resources/webapp/templates/home/screen/addDataSource.vm     
```
<tr> 
        <th>类型：</th>
        <td>
            <select id="sourceType" name="$dataMediaSourceGroup.type.key" onchange="changeform();" >
            <option value="ROCKETMQ">ROCKETMQ</option>
            <option value="HIVE">HIVE</option>
            <option value="PRESTODB">PRESTODB</option>
            <option value="HDFS">HDFS</option>
            <option value="KAFKA">KAFKA</option>
            <option value="HBASE">HBASE</option>
            <option value="ELASTICSEARCH">ELASTICSEARCH</option>
            <option value="CASSANDRA">CASSANDRA</option>
            <option value="MYSQL">MySQL</option>
            <option value="ORACLE">Oracle</option>
            <option value="GREENPLUM">GREENPLUM</option>
			</select><span class="red">*</span>
        </td>
      </tr>
```
还可以修改select控件选择后变化的js操作,显示提示信息：   
```
function changeform(){
else if (addSourceForm.sourceType.value=='ELASTICSEARCH'){
		$("#dsUrl").html("hosts:");
	}
```
保存后刷新页面，添加配置参数。   
hosts为：localhost:9300|otter|index-otter  
这里使用字符串表示ealsticsearch连接参数，使用|间隔。   
点击【验证连接数据源】，这里调用dwr的ajax请求，代码为：    
首先需要为/shared.common/src/main/java/com/alibaba/otter/shared/common/model/config/data/DataMediaType.java 增加ealsticsearch类型，不如不同版本都想一起支持，可以设多个类型。并添加isElasticsearch方法。   
```
public enum DataMediaType {
	ROCKETMQ,
	HIVE,
	PRESTODB,
	SHARDINGJDBC,
	GREENPLUM,
    /** mysql DB */
    MYSQL,
    /** oracle DB */
    ORACLE,
    /** elsaticsearch  */
    ELASTICSEARCH;

 public boolean isElasticSearch() {
        return this.equals(DataMediaType.ELASTICSEARCH);
    }
```
增加check支持elasticsearch   
/manager.biz/src/main/java/com/alibaba/otter/manager/biz/utils/DataSourceChecker.java   
```
    public String check(String name,String url, String username, String password, String encode, String sourceType) {
            if (sourceType.equalsIgnoreCase("ELASTICSEARCH")) {
                dbMediaSource.setType(DataMediaType.ELASTICSEARCH);
            }

           if (sourceType.equalsIgnoreCase("ELASTICSEARCH")){
                //获取es的client数据操作对象，能正确获取client对象，表示能连接上，参数正确
            	if (dataSourceCreator.getClient(dbMediaSource)==null){
            		return DATABASE_FAIL;
            	}
            }
``` 
修改DataSoutceCreator对象，建立适合各种数据源，该类是数据源连接的管理类，对于es,hbase等，连接对象在该类中做缓存处理，elasticsearch的如下：   
```
public Client getClient(DataMediaSource dataMediaSource) {
		Assert.notNull(dataMediaSource);
		DbMediaSource dbMediaSource = (DbMediaSource) dataMediaSource;
		Client client = esclientMap.get(dbMediaSource.getName());
		if (client == null) {
			String[] urls=StringUtils.split(dbMediaSource.getUrl(),"|");
			if (urls.length!=3)return null;
			String[] hosts = StringUtils.split(urls[0], ";");
			Settings settings = null;
			TransportClient tclinet=null;
			if (StringUtils.isNotEmpty(dbMediaSource.getUsername())) {
				settings = Settings.settingsBuilder().put("cluster.name", urls[1])
						.put("shield.user", dbMediaSource.getUsername() + ":" + dbMediaSource.getPassword())
						.put("client.transport.sniff", true).build();
				tclinet = TransportClient.builder().addPlugin(ShieldPlugin.class).addPlugin(DeleteByQueryPlugin.class)
						.settings(settings).build();
			} else {
				settings = Settings.settingsBuilder().put("cluster.name", urls[1])
						.put("client.transport.sniff", true).build();
				tclinet = TransportClient.builder().addPlugin(DeleteByQueryPlugin.class).settings(settings).build();
			}
			for (String host : hosts) {
				String[] hp = StringUtils.split(host, ":");
				try {
					tclinet.addTransportAddress(new InetSocketTransportAddress(InetAddress.getByName(hp[0]),
								NumberUtils.toInt(hp[1], 9300)));
				} catch (UnknownHostException e) {
					return null;
				}
			}
			IndicesExistsResponse response = tclinet.admin().indices().prepareExists(urls[2]).execute().actionGet();
			if (!response.isExists()) {
				return null;
			}
			esclientMap.put(dbMediaSource.getName(), tclinet);
		}
		return client;
	}
```   
点击保存后，数据源配置成功。   

4. 修改数据源配置：    
修改数据源页面，需要修改/manager.deployer/src/main/resources/webapp/templates/home/screen/editDataSource.vm  
与增加页面类似，增加select的选项。
```
<tr> 
        <th>类型：</th>
        <td>
            <select id="sourceType" name="$dataMediaSourceGroup.type.key"  onchange="changeform();">	
			<option value="ROCKETMQ" #if($source.type.isRocketMq()) selected="selected" #end>ROCKETMQ</option>
            <option value="HDFS" #if($source.type.isHDFS()) selected="selected" #end>HDFS</option>			
            	<option value="KAFKA" #if($source.type.isKafka()) selected="selected" #end>KAFKA</option>
            	<option value="HBASE" #if($source.type.isHBase()) selected="selected" #end>HBASE</option>
            	<option value="ELASTICSEARCH" #if($source.type.isElasticSearch()) selected="selected" #end>ELASTICSEARCH</option>
            	<option value="CASSANDRA" #if($source.type.isCassandra()) selected="selected" #end>CASSANDRA</option>
				<option value="MYSQL" #if($source.type.isMysql()) selected="selected" #end>MySQL</option>
				<option value="ORACLE" #if($source.type.isOracle()) selected="selected" #end>Oracle</option>
				<option value="GREENPLUM" #if($source.type.isGreenPlum()) selected="selected" #end>GREENPLUM</option>
			</select><span class="red">*</span>
        </td>
	  </tr>
```

5. 查看数据源：    
/manager.deployer/src/main/resources/webapp/templates/home/screen/dataSourceList.vm  
/manager.deployer/src/main/resources/webapp/templates/home/screen/dataSourceInfo.vm  
这里vm页面倒是不需要修改，但是处理数据的地方做了限制，需要增加判断。  
/manager.biz/src/main/java/com/alibaba/otter/manager/biz/config/datamediasource/impl/DataMediaSourceServiceImpl.java  
```
/**
     * 类型：数据库类型 Mysql和Oracle 用于DO对象转化为Model对象
     * 
     * @param dataMediaSourceDo
     * @return DataMediaSource
     */
    private DataMediaSource doToModel(DataMediaSourceDO dataMediaSourceDo) {

        DataMediaSource dataMediaSource = new DbMediaSource();
        try {
            if (dataMediaSourceDo.getType().isMysql() || dataMediaSourceDo.getType().isOracle()|| dataMediaSourceDo.getType().isGreenPlum()
            		||dataMediaSourceDo.getType().isElasticSearch()||dataMediaSourceDo.getType().isCassandra()
            		||dataMediaSourceDo.getType().isHBase()||dataMediaSourceDo.getType().isHDFS()
            		||dataMediaSourceDo.getType().isRocketMq() ||dataMediaSourceDo.getType().isKafka()) {
                dataMediaSource = JsonUtils.unmarshalFromString(dataMediaSourceDo.getProperties(), DbMediaSource.class);
            } else if (dataMediaSourceDo.getType().isNapoli() || dataMediaSourceDo.getType().isMq()) {
                dataMediaSource = JsonUtils.unmarshalFromString(dataMediaSourceDo.getProperties(), MqMediaSource.class);
            }

            dataMediaSource.setId(dataMediaSourceDo.getId());
            dataMediaSource.setGmtCreate(dataMediaSourceDo.getGmtCreate());
            dataMediaSource.setGmtModified(dataMediaSourceDo.getGmtModified());
        } catch (Exception e) {
            logger.error("ERROR ## change the dataMediaSource Do to Model has an exception");
            throw new ManagerException(e);
        }

        return dataMediaSource;
    }
```

  




