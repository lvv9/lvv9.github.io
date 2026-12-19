# DBeaver + ShardingSphere实现分表快捷查询

项目使用了分表（不分库），以某一列作为分表键，取前n位拼接一些后缀。
在使用DBeaver查询数据时，由于直接通过数据库驱动查询需要输入较多分表名，因而在AI的帮助下寻得久仰大名的ShardingSphere-JDBC来协助快捷查询。

## shardingsphere-jdbc-core
在安装DBeaver后第一步需要用ShardingSphere-JDBC驱动+数据库驱动实现间接访问数据库。
因而可以通过database--Driver Manager来新建ShardingSphere-JDBC驱动。
由于较新的驱动将原来的大包拆成了不同的小包，这里为了省事使用shardingsphere-jdbc-core来进行连接：
关键在于驱动lib中添加shardingsphere-jdbc-core+数据库驱动+数据库连接池（如druid）maven坐标。

## connection
新建数据库连接时，url填入jdbc:shardingsphere:absolutepath:/Path/To/config.yaml

## ShardingSphere配置
```yaml
databaseName: sharding # 避免DBeaver使用SELECT * FROM sharding.NewTable（而不是SELECT * FROM NewTable）时无法访问
dataSources:
  ds_0:
    dataSourceClassName: com.alibaba.druid.pool.DruidDataSource
    driverClassName: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/sharding # sharding是物理层使用的database
    username: root
    password: xxx
rules:
- !SHARDING
  tables:
    NewTable:
      actualDataNodes: ds_0.NewTable_${['10', '20']}0
      tableStrategy:
        standard:
          shardingColumn: account
          shardingAlgorithmName: account_inline
  shardingAlgorithms:
    account_inline:
      type: INLINE
      props:
        algorithm-expression: NewTable_${account.toString().substring(0, 2)}0 # 不支持动态逻辑表
```

## JDK
以上配置好后，进行连接报错instrument无法找到，这是由于mac版自带的jre是裁剪后的：
```shell
/Applications/DBeaver.app/Contents/Eclipse/jre/Contents/Home/bin/java --list-modules | grep java.instrument
```
安装了完整版后，参考原配置修改/Applications/DBeaver.app/Contents/Eclipse/dbeaver.ini -vm参数替换成完整版的.../Home/lib/libjli.dylib，可进行连接。
