## dtp2.0 使用手册； 注意2.0.0版本废弃（该版本事务提交有问题），使用2.0.2
### 1、阅读配置文件application.yml
#### 配置场景举例：
##### 客户端表A包括字段c1,c2； 接收端表B包含字段c1和c3，当A表新增数据时，传给表B，字段对应关系B.c1=A.c1 B.c3=A.c2
###### 客户端配置, application.yml内容：
```
    spring:
      profiles:
        active: datasource
    dtp:
      #1.只启动服务端使用：server，2.只启动客户端：client，3都启动：server,client
      startup: client
      #客户端配置
      client:
        #目的端地址，当任务表中没有配置目的端地址时，此信息生效，只能定义一个ip
        destAddress: 127.0.0.1|9800
        #线程池最大线程数
        threadCount: 5
        #连接池大小
        connPollSize: 5
        #读取超时时间, 秒
        idleTime: 300
        #字符串编码
        charset: UTF-8
        lengthFieldPrepender:
          #字节顺序: 大端BIG_ENDIAN，小段LITTLE_ENDIAN
          byteOrder: BIG_ENDIAN
          #长度字段占的字节数: 支持1, 2, 3, 4, or 8
          lengthFieldLength: 4
          #长度字段的值是否包含自身长度:
          lengthIncludesLengthFieldLength: false
        #业务参数
        #重传时间间隔（秒）
        interval: 60
        #每个任务表传输参数
        taskTables:
          #任务表名（自定义, 创建任务表的SQL见章节3）
          dtp_task:
            #或：表示该任务表需要传到一个或多个ip及ip组合名
            multipleIp: multipleIpName1
            #每次最大传输记录数：但需要传到多个ip的任务表, 只能每条传（对此情况该参数无效）
            batchCount: 10
        #多IP组合配置
        multipleIps:
            multipleIpName1: [127.0.0.1|9800]
        #数据配置：功能编码functionCode（为业务表名或自定义编码）
        functions:
          #功能编码，#如果以0开头，记得加英文双引号
          100:
            #数据类名(名字和接收端保一致就行，随便起)
            dataClassName1:
              #表名
              table: A
              #查询字段组合，用于查询A表的字段，和dtp_task表的query_col字段关系很大
              key: [c1]
              #字段改名，由老字段改成新字段
              rename: [c2=c3]
              #删除字段
              remove: []
              #合并字段："+", "|", "_"，   "+"代表合并字段值，要去掉"+";
              #注意：分隔符前要加$
              mergefields: [c4=c1$+c2$|c1]
            #数据类名，可以接着配置从表，不需要这可将下面的删除，这个例子中是不需要的，自行删除吧
            dataClassName2:
              #表名
              table: test
              #查询字段组合
              key: [id]
              #字段改名，由老字段改成新字段
              rename: []
              #删除字段
              remove: []
              #合并字段："+", "|", "_"，"+"代表合并字段值，要去掉"+", ； 在这些字符前加$，避免冲突
              mergefields:

```

###### 接收端端配置, application.yml内容：
```
spring:
  profiles:
    active: datasource
dtp:
  #1.只启动服务端使用：server，2.只启动客户端：client，3都启动：server,client
  startup: server
  #服务端配置
  server:
    #监听端口
    port: 9800
    #线程池最大线程数
    threadCount: 10
    #连接最大空闲时间，单位秒
    idleTime: 300
    #字符串编码
    charset: UTF-8
    #消息格式: 目前支持json和xml
    msgFormat: json
    #增删改的处理方式，
    #base: 新增：如果存在，不做处理; 更新： 不存在，不做处理。
    #force: 新增：如果存在，则更新; 更新： 不存在，新增。
    handleType: force
    #消息类型：目前支持行字符串和前置长度的字符串
    #前置长度的字符串
    lengthFieldPrepender:
      #字节顺序: 大端BIG_ENDIAN，小段LITTLE_ENDIAN
      byteOrder: BIG_ENDIAN
      #长度字段占的字节数: 支持1, 2, 3, 4, or 8
      lengthFieldLength: 4
      #长度字段的值是否包含自身长度:
      lengthIncludesLengthFieldLength: false

    #xml对应的类别，当msgFormat: xml，生效
    xml: dataClassXml
    #服务端表信息配置: 根据dataMap<dataClassName, List<Map>>中的dataClassName配置数据库表参数
    dataClasses:
      dataClassName1:
        #表名
        table: B
        #主键字段
        key: [c1]
        #生成SM任务表， 如果需要生成SM任务则配置下面的内容，这个例子是不需要的，自行删除吧
        smtask:
          table: t_server_ms
          #如果以0开头，记得加英文双引号
          taskCode: "002"
          #对应的业务表主键字段，生产SM任务表的REFPK的值
          key: [MSGid]
      #XML入库，接受车道C++数据入库，dataClassXml名称固定不能修改
      dataClassXml:
          #表名
          table: testn
          #主键字段
          key: [t_pk]
          #生成SM任务表
          smtask:
              table: smtable1
              taskcode: 003
              key: [pk]
```

### 2、数据源配置文件application-datasource.yml
### 启动命令
```
    java -jar dtp-${version}-SNAPSHOT.jar
```

### 3、任务表结构

-- mysql
```
CREATE TABLE `dtp_task` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `function_code` varchar(20) NOT NULL COMMENT '功能编码',
  `query_col` varchar(200) NOT NULL COMMENT '查询字段=值',
  `ip` varchar(20) DEFAULT NULL,
  `port` int(11) DEFAULT NULL,
  `oper_type` varchar(2) NOT NULL COMMENT '操作类型：I:新增；D:删除；U:更新',
  `send_status` int(11) NOT NULL DEFAULT '0' COMMENT '发送状态：0：待发送；2：发送失败',
  `fail_msg` varchar(500) DEFAULT NULL COMMENT '失败原因',
  `send_count` int(11) NOT NULL DEFAULT '0',
  `last_send_time` datetime DEFAULT NULL,
  `picture` varchar(500) DEFAULT NULL COMMENT '图片路径，多张图片使用逗号隔开',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INC
```