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

``` 
 

  




