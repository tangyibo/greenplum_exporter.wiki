# 一、Docker方式安装

```
docker run -d -p 9297:9297 -e GPDB_DATA_SOURCE_URL=postgres://gpadmin:password@10.17.20.11:5432/postgres?sslmode=disable inrgihc/greenplum-exporter:latest 
```

# 二、Centos7下rpm包安装

## 1、下载软件安装包

```
wget https://github.com/tangyibo/greenplum_exporter/releases/download/v1.1/greenplum_exporter-1.1-rhel7.x86_64.rpm
```

> 说明：该Exporter支持Greenplum V5.x及Greenplum V6.x等版本。

## 2、安装软件包

[root@localhost ~]# rpm -ivh greenplum_exporter-1.1-rhel7.x86_64.rpm 
准备中...                          ################################# [100%]
正在创建信箱文件: 文件已存在
正在升级/安装...
   1:greenplum_exporter-1.1-rhel7     ################################# [100%]

> 说明：软件默认安装在/usr/local/greenplum_exporter

## 3、配置数据库连接

修改/usr/local/greenplum_exporter/etc/greenplum.conf文件中配置的greenplum数据库服务器的地址和gpadmin账号的密码（可见下）。默认如下：

```
[root@localhost etc]# pwd
/usr/local/greenplum_exporter/etc
[root@localhost etc]# cat greenplum.conf 
GPDB_DATA_SOURCE_URL=postgres://gpadmin:gpadmin@127.0.0.1:5432/postgres?sslmode=disable
[root@localhost etc]# 
```

## 4、启动Expoter程序

```
systemctl start greenplum_exporter
systemctl status greenplum_exporter
```

## 5、验证

访问如下地址以检测验证成功安装：

```
curl http://127.0.0.1:9297/metrics
```

> 说明：如果访问不通，记得关闭主机的防火墙哦