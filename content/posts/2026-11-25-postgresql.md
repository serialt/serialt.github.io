+++
title = 'postgresql'
date = 2026-11-25T11:30:27+08:00
draft = false

tags = ["pg","postgresql","db"]
categories = ["Database"]

+++



# PostgreSQL

## 一、安装

docker 安装

```dockerfile
# docker-compose.yaml
version: "3"
services:
  postgres10-5432:
    image: "postgres:10-bullseye"
    container_name: postgres10-5432
    shm_size: "1gb"
    restart: always
    ports:
      - "5432:5432"
    volumes:
      - /data/postgresql:/var/lib/postgresql/data
      - $PWD/init.sql:/docker-entrypoint-initdb.d/init.sql
    environment:
      - POSTGRES_PASSWORD=xxxxxxxxxxx


# init.sql
CREATE USER db_user WITH CREATEDB ENCRYPTED PASSWORD 'xxxxxxxxxx';
alter user db_user superuser;

```

mac

```shell
### install 
# 安装指定版本需要加@,例如 @14
brew install postgresql@14

# 查看安装的包
[localhost@Sugar ~]🐳 brew list
==> Formulae
icu4c		openssl@1.1	postgresql@10	readline

# 查看包安装的位置
[localhost@Sugar ~]🐳 brew list postgresql@14
/opt/homebrew/Cellar/postgresql@14/14.12/bin/clusterdb
/opt/homebrew/Cellar/postgresql@14/14.12/bin/createdb
/opt/homebrew/Cellar/postgresql@14/14.12/bin/createuser
/opt/homebrew/Cellar/postgresql@14/14.12/bin/dropdb
/opt/homebrew/Cellar/postgresql@14/14.12/bin/dropuser
/opt/homebrew/Cellar/postgresql@14/14.12/bin/ecpg


# 配置环境变量
export PG_HOME="/opt/homebrew/opt/postgresql@14"
export PATH=$PG_HOME/bin:$PATH

# 加载环境变量
source ~/.bash_profile


### 初始化数据库
# 查看版本
[localhost@Sugar ~]🐳 pg_ctl -V
pg_ctl (PostgreSQL) 14.12 (Homebrew)

# 初始化数据库
initdb --locale=C -E UTF-8 /opt/homebrew/var/postgresql@14

# 启动服务
brew services start postgresql@14

# 停止服务
brew services start postgresql@14

# 非后台启动
/opt/homebrew/opt/postgresql@14/bin/postgres -D /opt/homebrew/var/postgresql@14
```



## 二、配置

### 1、修改数据库时区

```
postgres=# show timezone;
 TimeZone 
----------
 Etc/UTC
(1 row)


sed -i "s+timezone = 'Etc/UTC'+timezone = 'Asia/Shanghai" postgresql.conf
sed -i "s+log_timezone = 'Etc/UTC'+log_timezone = 'Asia/Shanghai'" postgresql.conf


postgres=# select pg_reload_conf();
 pg_reload_conf 
----------------
 t
(1 row)


postgres=# show timezone;
   TimeZone    
---------------
 Asia/Shanghai
(1 row)
```



### 2、sql使用

查询数据库大小：

```sql
select datname, pg_size_pretty (pg_database_size(datname)) AS size from pg_database order by size; 
```

查看表大小

```sql
--数据库中单个表的大小（不包含索引）

select pg_size_pretty(pg_relation_size('表名'));

--查出所有表（包含索引）并排序
SELECT table_schema || '.' || table_name AS table_full_name, pg_size_pretty(pg_total_relation_size('"' || table_schema || '"."' || table_name || '"')) AS size
FROM information_schema.tables
ORDER BY
pg_total_relation_size('"' || table_schema || '"."' || table_name || '"') DESC limit 20;

--查出表大小按大小排序并分离data与index
SELECT
table_name,
pg_size_pretty(table_size) AS table_size,
pg_size_pretty(indexes_size) AS indexes_size,
pg_size_pretty(total_size) AS total_size
FROM (
SELECT
table_name,
pg_table_size(table_name) AS table_size,
pg_indexes_size(table_name) AS indexes_size,
pg_total_relation_size(table_name) AS total_size
FROM (
SELECT ('"' || table_schema || '"."' || table_name || '"') AS table_name
FROM information_schema.tables
) AS all_tables
ORDER BY total_size DESC
) AS pretty_sizes


-- 修改用户密码
ALTER USER postgres with password 'hello_world';

-- 修改数据库名
alter  database  db1  rename  to  db2;
```

schema 管理

```sql
-- 创建schema
create schema test;

-- 查看schema
\dn

-- 修改schema 属主
alter schema test owner to highgo; 

-- 修改schema名称
alter schema test rename to testa; 

create schema test authorization highgo;;

-- 切换schema
set search_path to test_schema
```

修改数据库名

```sql
-- 修改数据库名
alter database src_dbname rename to dst_dbname;

-- 将数据库的名称由database2改成database1
UPDATE pg_database SET datname = 'database1' WHERE datname = 'database2';
```

慢查询配置

```shell
# postgresql.conf
# 10s
log_min_duration_statement=10000

# 热加载配置
postgres=# select pg_reload_conf();
1

# 查看配置：
postgres=# show log_min_duration_statement;

log_min_duration_statement
----------------------------
10s
(1 row)

# 也可以针对某个用户或者某数据库进行设置：
postgres=# alter database test set log_min_duration_statement=5000;


# sql 查询慢语句，超过1s
postgres=# select * from pg_stat_activity where state<>'idle' and now()-query_start > interval '1 s' order by query_start;



select * from pg_stat_activity where state<>'idle' and now()-query_start > interval '5 s' order by query_start;
```

```shell
# 断开数据库连接

select pg_terminate_backend(pid) from (select pid from pg_stat_activity where datname = 'db_name' ) as a;

# 创建一个数据库归属其他用户
create database 'db_name' OWNER db_user;

# 查看数据库连接数
select count(*) from pg_stat_activity;

select * from pg_stat_activity;

# 查询数据库最大连接数，默认是100
postgres=> show max_connections;

# docker 部署到数据库修改最大连接数
# 进入容器，修改最大连接数
root@ip142:~# docker exec -ti postgres10-5433 bash
root@568a83e098a5:/# sed  -ri   '/max_connections/c max_connections = 2000' /var/lib/postgresql/data/postgresql.conf


# sql 加载配置
select pg_reload_conf();
```

用户只读权限设置：https://blog.csdn.net/qq_41018743/article/details/105492884

```sql
-- 以super user创建只读用户
CREATE USER readonly WITH PASSWORD '*****';

-- 以super user设置用户默认事务只读
alter user readonly set default_transaction_read_only=on;


-- 使用数据库的创建所有者去执行以下操作
-- 增加连接数据库权限
GRANT CONNECT ON DATABASE testDB to readonly;

-- 切换到 testDB
\c testDB;

-- 赋予用户权限访问public模式
GRANT USAGE ON SCHEMA public to readonly;

-- 赋予表序列查看权限
GRANT SELECT ON ALL SEQUENCES IN SCHEMA public TO readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly;


-- 新增加的表都默认增加权限
alter default privileges in schema public grant select on tables to readonly; 

-- 新增加的序列都默认增加权限
alter default privileges in schema public grant select on SEQUENCES to readonly;


```



## 三、从库配置

参考链接：https://help.aliyun.com/document_detail/53096.html

### 1、配置PostgreSQL主节点

1）输入以下SQL语句创建数据库账号replica，并设置密码及登录权限和备份权限。

本示例中将密码设置为`replica`。

```sql
CREATE ROLE replica login replication encrypted password 'replica';
CREATE ROLE replica login replication encrypted password 'rRweb9iojLxhVeWNddddddddddd';
```

2）修改配置文件

`data/pg_hba.conf`

在`IPv4 local connections`段添加下面两行内容。

```python
host    all             all             <从节点的VPC IPv4网段>          md5     #允许VPC网段中md5密码认证连接
host    replication     replica         <从节点的VPC IPv4网段>          md5     #允许用户从replication数据库进行数据同步
```

`postgresql.conf`

```shell
listen_addresses = '*'   #监听的IP地址
wal_level = hot_standby  #启用热备模式
synchronous_commit = on  #开启同步复制
max_wal_senders = 32     #同步最大的进程数量
wal_sender_timeout = 60s #流复制主机发送数据的超时时间
max_connections = 100    #最大连接数，从库的max_connections必须要大于主库的
```

修改完后重启服务



### 2、从节点上操作

参考链接：https://blog.51cto.com/u_13482808/6875114

```bash
pg_basebackup --help 
用法：
  pg_basebackup [选项] ...

控制输出的选项：
  -D, --pgdata=DIRECTORY 接收基本备份到目录，如果不存在会自动创建
  -F, --format=p|t       输出格式（plain,直接拷贝数据文件，tar 配合 -z -Z 进行打包压缩）
  -r, --max-rate=RATE         传输数据目录的最大传输速率（以 kB/s 为单位，或使用后缀“k”或“M”）
  -R,--write-recovery-conf 是否输出recovery-conf文件，方便后续使用备份快速搭建出从节点
  -T, --tablespace-mapping=OLDDIR=NEWDIR 将 OLDDIR 中的表空间重定位到 NEWDIR
      --waldir=WALDIR             预写日志目录的位置
  -X, --wal-method=none|fetch|stream 包含指定方法所需的 WAL 文件
  -z, --gzip                   压缩 tar 输出
  -Z, --compress=0-9    使用给定的压缩级别压缩 tar 输出

常规选项：
  -c, --checkpoint=fast|spread 设置快速或扩展检查点
  -C, --create-slot   创建复制槽
  -l, --label=LABEL  设置备份标签
  -n, --no-clean     出错后不清理
  -N, --no-sync     不等待更改安全写入磁盘
  -P, --progress    显示进度信息
  -S, --slot=SLOTNAME 要使用的复制槽
  -v, --verbose 输出详细信息
  -V, --version 输出版本信息，然后退出
      --no-slot 防止创建临时复制槽
      --no-verify-checksums 不验证校验和
  -?, --help 显示此帮助，然后退出

连接选项：
  -d, --dbname  数据库名称
  -h, --host      数据库服务器主机ip或套接字目录
  -p, --port      数据库口号
  -s, --status-interval=状态包发送到服务器的间隔时间（以秒为单位）
  -U, --username 连接用户，要有super权限
  -w, --no-password 从不提示输入密码
```



1）备份数据

使用pg_basebackup基础备份工具指定备份目录。

```shell
#保持pg data目录格式
pg_basebackup -h 192.168.1.1 -p 5432 -U replica -D /data/test -cfast -Xs -Pv

# 自动创建recovery.conf 
pg_basebackup -h 192.168.1.1 -p 5432 -U replica -D /data/test -cfast -Xs -Pv -R

# 打包成tar文件
pg_basebackup -h 192.168.1.1 -p 5432 -U replica -D /data/test -cfast -Xs -Pv -Ft

# 打包成tar.gz文件
pg_basebackup -h 192.168.1.1 -p 5432 -U replica -D /data/test -cfast -Xs -Pv -Ft -z 


```

新建并修改recovery.conf配置文件。

```shell
vim /var/lib/pgsql/11/data/recovery.conf

####分别找到以下参数，并将参数修改为以下内容：
standby_mode = on     #声明此节点为从库
primary_conninfo = 'host=<主节点IP> port=5432 user=replica password=replica' #对应主库的连接信息
recovery_target_timeline = 'latest' #流复制同步到最新的数据
```

修改postgresql.conf文件

```shell
max_connections = 1000             # 最大连接数，从节点需设置比主节点大
hot_standby = on                   # 开启热备
max_standby_streaming_delay = 30s  # 数据流备份的最大延迟时间
wal_receiver_status_interval = 5s  # 从节点向主节点报告自身状态的最长间隔时间
hot_standby_feedback = on          # 如果有错误的数据复制向主进行反馈
```

修改数据目录的权限

```
chown -R postgres.postgres /var/lib/pgsql/11/data
```

启动服务



### 3、验证

1）在主节点中运行以下命令，查看sender进程。

```undefined
ps aux |grep sender
```

返回结果如下，表示可成功查看到sender进程。

```yaml
postgres  2916  0.0  0.3 340388  3220 ?        Ss   15:38   0:00 postgres: wal sender     process replica 192.168.**.**(49640) streaming 0/F01C1A8
```

2）在从节点中运行以下命令，查看receiver进程。

```undefined
ps aux |grep receiver
```

返回结果如下，表示可成功查看到receiver进程。

```yaml
postgres 23284  0.0  0.3 387100  3444 ?        Ss   16:04   0:00 postgres: wal receiver process   streaming 0/F01C1A8
```

3）在主节点中进入PostgreSQL交互终端，输入以下SQL语句，在主库中查看从库状态。

```sql
select * from pg_stat_replication;
```

返回结果如下，表示可成功查看到从库状态。

```sql
pid | usesysid | usename | application_name | client_addr | client_hostname | client_port | backend_start | backend_xmin | state | sent_location | write_locati
on | flush_location | replay_location | sync_priority | sync_state 
------+----------+---------+------------------+---------------+-----------------+------------- +-------------------------------+--------------+-----------+---------------+-------------
---+----------------+-----------------+---------------+------------
2916 | 16393 | replica | walreceiver | 192.168.**.** | | 49640 | 2017-05-02 15:38:06.188988+08 | 1836 | streaming | 0/F01C0C8 | 0/F01C0C8 
| 0/F01C0C8 | 0/F01C0C8 | 0 | async
(1 rows)
```



### 4、查看主从延迟

如果主库没有插入或者修改的数据的sql执行，主从同步的延时会逐渐增加

```sql
select now() - pg_last_xact_replay_timestamp() AS replication_delay;
```



## 四、cloudnative-pg

CloudNativePG（简称 CNPG）是一个开源的 Kubernetes Operator，专门用于管理 PostgreSQL 集群的完整生命周期。它最初由 EDB 创建，后捐赠给 CNCF，并于 2026 年 11 月正式成为 CNCF 孵化项目。项目采用 Apache 2.0 许可证，目标是让 PostgreSQL 在 Kubernetes 上以云原生方式运行，无需依赖外部故障转移工具。

#### 核心架构与设计理念

CNPG 的核心是一个名为 `Cluster` 的自定义资源（CRD），它声明式地描述一个 PostgreSQL 集群：一个主实例负责写入，零个或多个副本实例负责高可用和读扩展。与传统方案不同，CNPG **不使用 StatefulSet** 来管理 PostgreSQL 实例，而是由 Operator 直接管理 Pod 和卷，从而实现对故障转移、滚动更新和自愈的精细控制

每个 PostgreSQL Pod 内运行一个 **Instance Manager** 作为 PID 1，负责管理 PostgreSQL 进程的生命周期、执行主库提升、报告健康状态和复制延迟，并响应 Kubernetes 探针。整个架构没有 Sidecar 容器，保持简洁。



**主要功能**

- **高可用与自愈**：自动故障转移（基于最新数据的副本提升为主库），失败副本自动重建。1.30 版本引入了基于 Lease 的主库选举机制，进一步收紧切换窗口。
- **声明式管理**：通过 Kubernetes 清单管理 PostgreSQL 配置、角色、数据库、扩展等。1.30 新增 `DatabaseRole` CRD，支持 GitOps 友好的角色管理，并可自动签发 TLS 客户端证书实现免密认证。
- **备份与恢复**：通过 CNPG-I 插件架构支持持续物理备份和恢复，包括 WAL 归档、全量备份、时间点恢复（PITR）。社区维护的 Barman Cloud 插件是推荐的对象存储备份方案。
- **连接池**：内置基于 PgBouncer 的连接池支持。
- **副本集群**：支持跨多个 Kubernetes 集群的分布式 PostgreSQL 拓扑，适用于混合云和多云场景。
- **监控**：内置 Prometheus 指标导出器，默认监听 9187 端口。

```
              Go Backend
                   |
                   |
           pg18-rw:5432
                   |
          +--------+--------+
          |        |        |
        pg-1     pg-2     pg-3
        Primary  Replica  Replica
          |        ^        ^
          +--------+--------+
             Streaming
             Replication

          CloudNativePG
              Operator
```

### 安装

```
helm repo add cnpg https://cloudnative-pg.github.io/charts
helm repo update

helm upgrade --install cnpg \
  cnpg/cloudnative-pg \
  --namespace app \
  --create-namespace
  
  
kubectl get pods -n app

kubectl get crd clusters.postgresql.cnpg.io
```

### 创建集群

```bash
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: pg18
  namespace: database

spec:
  instances: 3

  imageName: ghcr.io/cloudnative-pg/postgresql:18.7-system-trixie

  bootstrap:
    initdb:
      database: app
      owner: app
      secret:
        name: pg18-superuser

  storage:
    # k3s
    # storageClass: local-path
    # docker desktop
    # storageClass: hostpath
    size: 10Gi

  resources:
    requests:
      memory: 1Gi
      cpu: 500m
    limits:
      memory: 2Gi
      cpu: "2"

  postgresql:
    parameters:
      max_connections: "200"
      shared_buffers: "512MB"
      wal_level: replica
      max_wal_senders: "10"
      max_replication_slots: "10"

  affinity:
    enablePodAntiAffinity: true
    topologyKey: kubernetes.io/hostname
    # 单节点改成 preferred,否则为required
    podAntiAffinityType: preferred

#   monitoring:
#     enablePodMonitor: true
```

这里有几个重点：

- `instances: 3`：一个主库、两个备库。
- `affinity`：尽可能将数据库实例分散到不同节点。
- `storage`：每个实例独立 PVC。
- `monitoring`：启用 Prometheus PodMonitor。

注意：`PodMonitor` 需要集群已经安装 Prometheus Operator CRD。如果你的 Prometheus 是普通 Prometheus + Alloy 方案，可以先关闭 `enablePodMonitor`，后续再配置 Prometheus 抓取 9187 端口。



### 连接PG

CloudNativePG 自动创建三个 Service。

主要使用下面三个：

| Service   | 用途         | 语义                                  |
| --------- | ------------ | ------------------------------------- |
| `pg18-rw` | 主库读写     | **Read-Write**，始终指向当前主实例    |
| `pg18-ro` | 备库只读     | **Read-Only**，指向所有健康副本       |
| `pg18-r`  | 所有可用实例 | **Read**，指向所有可用实例（主+副本） |

```
pg18-rw.database.svc.cluster.local:5432

dsn := "host=pg18-rw.database.svc.cluster.local " +
    "user=app " +
    "password=ChangeMe-StrongPassword " +
    "dbname=app " +
    "port=5432 " +
    "sslmode=require " +
    "TimeZone=Asia/Shanghai"

db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
if err != nil {
    panic(err)
}
```

### 验证故障切换

查看主库：

```
kubectl get pods -n database -o wide

kubectl get cluster pg18 -n database
```

使用 CNPG 插件查看集群：

```bash
https://github.com/cloudnative-pg/cloudnative-pg/releases/download/v1.30.2/kubectl-cnpg_1.30.2_darwin_arm64.tar.gz


kubectl cnpg status pg18 -n database
Instances status
Name    Current LSN  Replication role  Status  QoS        Manager Version  Node
----    -----------  ----------------  ------  ---        ---------------  ----
pg18-2  0/9004728    Primary           OK      Burstable  1.30.2           docker-desktop
pg18-1  0/9004728    Standby (async)   OK      Burstable  1.30.2           docker-desktop
pg18-3  0/9004728    Standby (async)   OK      Burstable  1.30.2           docker-desktop
```

```
# 模拟主库故障
kubectl delete pod pg18-1 -n database

注意：实际主库 Pod 名称以 kubectl get pods 为准。
kubectl get pods -n database -w

# CNPG 会检测主库故障，并根据集群状态选择合适的副本提升为主库,应用不需要修改连接地址。
pg18-rw.database.svc.cluster.local:5432

```

### 数据备份

CloudNativePG + Barman Cloud Plugin + S3 / MinIO / OBS

实现：

- 定时全量备份。
- WAL 持续归档。
- 时间点恢复（PITR）。
- 异地备份。

```
helm upgrade --install plugin-barman-cloud \
  cnpg/plugin-barman-cloud \
  --namespace app
```

配置对象存储

```bash
postgresql/
├── namespace.yaml
├── secret.yaml
├── cluster.yaml
├── pooler.yaml
└── backup/
    ├── objectstore.yaml
    └── scheduled-backup.yaml
    
# backup/secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: pg18-s3-credentials
  namespace: database
type: Opaque
stringData:
  ACCESS_KEY_ID: "YOUR_ACCESS_KEY"
  ACCESS_SECRET_KEY: "YOUR_SECRET_KEY"
  
  
# backup/objectstore.yaml  
apiVersion: barmancloud.cnpg.io/v1
kind: ObjectStore
metadata:
  name: pg18-backup
  namespace: database

spec:
  configuration:
    # S3 Bucket 和备份目录
    destinationPath: s3://postgres-backup/pg18

    # S3 兼容存储地址
    endpointURL: https://s3.example.com

    s3Credentials:
      accessKeyId:
        name: pg18-s3-credentials
        key: ACCESS_KEY_ID

      secretAccessKey:
        name: pg18-s3-credentials
        key: ACCESS_SECRET_KEY

    # WAL 归档压缩
    wal:
      compression: gzip

    # 全量备份压缩
    data:
      compression: gzip

  # 保留最近 30 天的备份
  retentionPolicy: "30d"
```

在现有 `cluster.yaml` 的 `spec` 下增加：

```
imageName: ghcr.io/cloudnative-pg/postgresql:18.7-standard-trixie
```

**配置自动定时备份**

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: ScheduledBackup
metadata:
  name: pg18-daily-backup
  namespace: database

spec:
  # 每天凌晨 2 点
  schedule: "0 0 2 * * *"

  backupOwnerReference: self

  cluster:
    name: pg18

  method: plugin

  pluginConfiguration:
    name: barman-cloud.cloudnative-pg.io
```

部署

```bash
# 1. 创建凭据
kubectl apply -f backup/secret.yaml

# 2. 创建对象存储
kubectl apply -f backup/objectstore.yaml

# 3. 启用 PostgreSQL WAL 归档
kubectl apply -f cluster.yaml

# 4. 创建自动备份计划
kubectl apply -f backup/scheduled-backup.yaml
```

手动备份

```bash
kubectl cnpg backup pg18 \
  -n database \
  --method=plugin \
  --plugin-name=barman-cloud.cloudnative-pg.io
  
kubectl get backup -n database -w  
```



### 恢复数据库

Barman Cloud Plugin 支持两种恢复方式：

1. 完整恢复：恢复最近一次可用的基础备份。
2. PITR：恢复到指定时间点。

注意，恢复操作不是直接覆盖现有数据库，而是创建一个新的 PostgreSQL Cluster，再从对象存储恢复数据并重放 WAL。

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: pg18-restore
  namespace: database

spec:
  instances: 3

  imageName: ghcr.io/cloudnative-pg/postgresql:18.7-standard-trixie

  bootstrap:
    recovery:
      source: pg18-backup

  externalClusters:
    - name: pg18-backup
      plugin:
        name: barman-cloud.cloudnative-pg.io
        parameters:
          barmanObjectName: pg18-backup
          serverName: pg18

  storage:
    size: 50Gi
```

这是完整恢复的基础示例。PITR 还需要在 `bootstrap.recovery` 中配置 `recoveryTarget.targetTime`。



### 配置连接池

```yaml

apiVersion: postgresql.cnpg.io/v1
kind: Pooler
metadata:
  name: pg18-pooler-rw
  namespace: database

spec:
  cluster:
    name: pg18

  instances: 2

  type: rw

  pgbouncer:
    poolMode: transaction

    parameters:
      # 客户端最大连接数（每个 Pod）
      max_client_conn: "500"

      # 每个用户/数据库池的默认服务端连接数
      default_pool_size: "20"

      # 每个池的最小服务端连接数
      min_pool_size: "5"

      # 额外预留连接
      reserve_pool_size: "5"
      reserve_pool_timeout: "3"

      # 单数据库服务端连接上限
      max_db_connections: "100"

      # 超时设置
      server_idle_timeout: "600"
      client_idle_timeout: "600"
      query_wait_timeout: "120"

      # 统计信息刷新间隔
      stats_period: "60"

  template:
    metadata:
      labels:
        app: pg18-pooler
    spec:
      containers:
        - name: pgbouncer
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi

      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                topologyKey: kubernetes.io/hostname
                labelSelector:
                  matchLabels:
                    app: pg18-pooler

```

这里有两个重要概念：

- `max_client_conn`：每个 PgBouncer Pod 能接受的客户端连接数。
- `default_pool_size`：每个用户/数据库连接池允许建立的默认 PostgreSQL 后端连接数。