# ELK
仅以此wiki，纪念1周时间才搞出来的docker版ELK环境。

ELK 由 Elasticsearch, Logstash, Kibana 三个开源组件组成。
具体可参照官网 [elastic](https://www.elastic.co/) 的说明，之后重点阅读 [guide](https://www.elastic.co/guide/index.html) 章节。

ELK的环境采用docker的方式进行部署，docker hub上有一个elk整合后的image **sebp/elk**, 还有Elasticsearch, Logstash, Kibana 单独的image，但是这三个镜像的版本是v5的，现在最新的版本是v6+，所以这三个版本在docker hub上已经不被推荐使用了，如果想下载最新的镜像需要通过 [docker elastic](https://www.docker.elastic.co/) 进行pull。我这里采用的是**docker hub**上的 **sebp/elk** 镜像，版本为**6.1.2**。

如果阅读过 [elastic](https://www.elastic.co/) 的官网会发现，现在的ELK添加了一个Beats(FileBeat)组件，sebp/elk 镜像默认也支持的是这种模式，但这需要将Application和FileBeat部署在同一台机器上，而我的机器没有安装FileBeat环境，所以采用的是TCP方式的ELK。

## docker ELK 部署
### 阅读 [elk-docker](http://elk-docker.readthedocs.io) 后会发现讲解的内容很多，但是没有具体的执行步骤，下面为我这一周内跨过的坑，很深很深。
### 采用TCP的方式将Application的log，以json的格式发送到logstash。

### step 1 安装 ELK 容器
`docker run -d --name elk -p 5601:5601 -p 9200:9200 -p 5000:5044 sebp/elk`  
建议采用默认的内存大小创建container，这将使用**3G**左右内存,我曾经使用ES_HEAP_SIZE/LS_HEAP_SIZE参数进行内存设置，导致logstash server 启动失败。都是眼泪。
* 端口解释  
    5601 (Kibana web interface).   
    9200 (Elasticsearch JSON interface).  
    9300 (Elasticsearch TCP transport -- cluster)  
    5044 (Logstash Beats interface -- Beats).  
    5000 removed (Logstash TCP interface -- 从v5时，默认使用Beats方式，所以不再暴露5000端口。)   
可通过 `docker port elk` 检查端口情况，但作用不大，具体还要看container内的端口暴露情况。  
可以使用 `docker stats` 对docker 内的container 进行监控。  
### step 2 更改容器
`docker exec -it elk /bin/bash`   
#### 检查容器内部端口   
（非必须操作，但强烈建议执行。不要像我似的在第7天才发现logstash端口没有开放）  
容器采用的是ubuntu环境，没有安装netstat命令，通过`apt install net-tools`安装，执行`netstat -antp`命令，看到9200/5601/5044 三个端口说明ELK组件部署成功。
#### 安装logstash插件  
默认的input插件为logstash-input-betas，我采用的是tcp，需安装tcp插件，时间有点长，需要耐心等待  
`logstash-input-tcp` 插件  
`sh /opt/logstash/bin/logstash-plugin install logstash-input-tcp`  

application发送的log格式为json形式，需安装json插件  
`logstash-codec-json_lines` 插件  
`sh /opt/logstash/bin/logstash-plugin install logstash-codec-json_lines`  
#### 更改logstash配置文件  
配置文件地址  
`/etc/logstash/conf.d`
创建logstash.conf配置文件
```xml
input {
  tcp {
    port => 5044
    codec => json_lines
  }
}

output {
  elasticsearch {
    hosts => ["localhost"]
  }
}
``` 
说明：elasticsearch index 使用默认的设置`index => logstash-*`  
删除原有配置文件 

#### Creating a dummy log entry   
`/opt/logstash/bin/logstash -e 'input { stdin { } } output { elasticsearch { hosts => ["localhost"] } }'`  
生成一个`logstash-@timestamp`格式的log文件，kibana会根据这个创建索引。  
#### 重启logstash service  
`service logstash restart`

### step 3 kibana index创建
访问 `http://localhost:5601` ，创建index名字为默认的`logstash-*`。

### step 4 Application (Spring Boot)侧log设置
#### spring 的log默认使用的是log4j，需要更改为logback。  
1. `pom.xml`  
```xml
<dependency>
    <groupId>net.logstash.logback</groupId>
    <artifactId>logstash-logback-encoder</artifactId>
    <version>4.11</version>
</dependency>  
```
2. 添加`logback-spring.xml`  
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <appender name="stash" class="net.logstash.logback.appender.LogstashTcpSocketAppender">
      <destination>localhost:5000</destination>

      <!-- encoder is required -->
      <encoder class="net.logstash.logback.encoder.LogstashEncoder" />
  </appender>

  <root level="DEBUG">
      <appender-ref ref="stash" />
  </root>
</configuration>
```
# 访问kibana进行测试  
`http://localhost:5601/app/kibana#/discover`  

  
