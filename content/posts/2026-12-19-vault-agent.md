+++
title = 'vault-agent'
date = 2026-12-19T11:45:27+08:00
draft = false

tags = ["vault-agent"]
categories = ["vault-agent"]

+++

## Vault Agent Injector

Vault Agent Injector 是 HashiCorp 官方提供的 Kubernetes 集成组件，本质上是一个 **Mutation Webhook Controller**。它通过拦截 Pod 的创建事件，自动向 Pod 中注入 Vault Agent 容器，将 Vault 中的密钥渲染到共享内存卷，使业务容器无需感知 Vault 即可直接读取密钥文件。



Vault 严格来说**不是配置中心**，而是**密钥管理平台**。它和 Apollo、Nacos 解决的是不同层面的问题：前者管“密码、证书、API Key 怎么安全地给出去”，后者管“应用参数怎么集中管理、动态下发”

多个对比资料都把 Vault 归入“密钥与敏感数据安全管理”类别，而非通用配置中心。它的设计哲学是**安全优先**，核心能力围绕敏感数据的加密存储、访问控制、动态凭证和审计展开。



**Vault 真正擅长的事**

Vault 的价值不在“存”，而在“管”：

- **动态密钥**：数据库密码不是写死的，而是应用请求时 Vault 临时生成一个账号，给 1 小时有效期，到期自动回收。应用甚至不知道真实的 root 密码是什么。
- **租约与轮换**：凭证自带 TTL，过期自动失效，减少长期密钥泄露的风险。
- **完整审计**：谁在什么时候读了哪个密钥，全程记录。
- **强访问控制**：基于路径的策略（Policy），精细到每个密钥的读写权限。



**与专用配置中心的差异**

| 能力                     | Vault Agent Injector     | 典型配置中心（如 Spring Cloud Config） |
| :----------------------- | :----------------------- | :------------------------------------- |
| 敏感配置存储             | 强项，加密、审计、租约   | 通常明文或弱加密                       |
| 非敏感配置管理           | 可做，但不擅长           | 强项，支持 Git 后端、版本管理          |
| 动态密钥（数据库凭证等） | 原生支持，自动轮换       | 不支持                                 |
| 配置变更推送             | 轮询（refresh-interval） | 通常支持推送（Bus/Webhook）            |
| 应用侵入性               | 零代码侵入，读文件即可   | 需要 SDK 或客户端依赖                  |

Vault Agent Injector 适合**以敏感配置为主、需要自动轮换**的场景，尤其是数据库动态凭证、API 密钥、TLS 证书等。如果配置以非敏感的业务参数为主，且需要频繁变更和版本追溯，专用配置中心更合适。两者也可以组合使用：非敏感配置走 ConfigMap 或配置中心，敏感部分由 Vault Agent Injector 注入到文件中，应用通过 `spring.config.import` 等方式合并加载。





### 一、介绍

Injector 监听 Kubernetes 的 Pod `CREATE` 和 `UPDATE` 事件。当它发现 Pod 带有注解 `vault.hashicorp.com/agent-inject: true` 时，会根据其他注解修改 Pod 规格。修改主要包括：

- **挂载共享内存卷**：所有容器都会挂载一个位于 `/vault/secrets` 的共享内存卷，用于接收 Vault Agent 渲染的密钥。
- **注入 Agent 容器**：可注入 **Init 容器**（在主容器启动前预先填充密钥）和 **Sidecar 容器**（随 Pod 持续运行，持续认证并刷新密钥）。两者均可通过注解禁用。
- **可选挂载**：支持挂载包含 TLS 证书的 Secret 卷，或包含 Vault Agent 配置文件的 ConfigMap 卷，用于高级定制。

#### 认证方式

主要依赖 Pod 绑定的 **Kubernetes Service Account** 进行认证。该 Service Account 需要在 Vault 中绑定相应的角色和策略，才能获取目标密钥的访问权限。官方不建议将 Vault 角色绑定到 Pod 的默认 Service Account 上。



#### 整体架构

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────┐
│  Vault      │◄────│ Vault Agent      │────►│  Go 应用     │
│  (k3s内/外) │     │ Injector (webhook)│     │ (读 /vault/ │
└─────────────┘     └──────────────────┘     │  secrets/)  │
                           │                  └─────────────┘
                    ┌──────┴──────┐
                    │ Init 容器    │  首次认证 + 拉取密钥
                    │ Sidecar 容器 │  持续续期 + 刷新文件
                    └─────────────┘
```

Injector 是一个 mutating webhook，拦截 Pod 创建请求，自动注入 Vault Agent 容器。



### 二、前置条件

| 条件            | 说明                                    |
| --------------- | --------------------------------------- |
| k3s 集群        | 已运行，`kubectl` 可正常操作            |
| Vault 服务      | 可在 k3s 内（Helm 部署）或外部独立部署  |
| Kubernetes Auth | Vault 中已启用 `kubernetes` 认证方法    |
| ServiceAccount  | Go 应用 Pod 使用的 SA 已绑定 Vault 角色 |

**连通性要求**：Kubernetes API 能访问 Injector 的 443 端口；Injector 能访问 Kubernetes API；Pod 能访问 Vault。

#### 1、vault 服务端配置

启用 Kubernetes 认证

```bash
# 在 Vault 中启用 kubernetes 认证（若尚未启用）
vault auth enable kubernetes

# 配置 kubernetes 认证，指向 k3s API
vault write auth/kubernetes/config \
    kubernetes_host="https://<k3s-api-server>:6443" \
    kubernetes_ca_cert=@/var/run/secrets/kubernetes.io/serviceaccount/ca.crt \
    token_reviewer_jwt="$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)"
```

若 Vault 运行在 k3s 集群内，`kubernetes_host` 可使用 `https://kubernetes.default.svc`。

#### 2、创建策略和角色

```bash
# 策略：允许读取 Go 应用所需的 KV v2 密钥，v2带版本管理
vault policy write  app-policy - <<EOF
path "secret/data/bot/*" {
  capabilities = ["read"]
}
EOF

# 绑定 ServiceAccount 到 Vault 角色
vault write auth/kubernetes/role/app \
    bound_service_account_names="app" \
    bound_service_account_namespaces="app" \
    policies="app-policy" \
    ttl=1h
```

#### 3、写入测试密钥

```bash
vault kv put secret/data/bot \
    db_host="10.0.1.50" \
    db_user="app_reader" \
    db_password="s3cr3t-p@ss"
```



#### 三、vault agent

启用vault agent，安装的时候需要设置injector为true

```bash
helm repo add hashicorp https://helm.releases.hashicorp.com
helm repo update

helm install vault hashicorp/vault \
    --namespace vault \
    --create-namespace \
    --set injector.enabled=true \
    --set injector.replicas=1
```

外部vault

```bash
helm install vault-injector hashicorp/vault \
    --namespace vault \
    --create-namespace \
    --set injector.enabled=true \
    --set server.enabled=false
```

验证

```bash
kubectl get pods -n vault
# 应看到 vault-agent-injector-xxxx 处于 Running 状态
```



### 四、应用

#### 1、deploy 配置

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app
  namespace: app
---
apiVersion: v1
kind: Pod
metadata:
  name: vault-agent-test
  namespace: app
  annotations:
    vault.hashicorp.com/agent-inject: "true"
    vault.hashicorp.com/role: "app"
    vault.hashicorp.com/secret-volume-path-config.yaml: "/opt/config"
    vault.hashicorp.com/agent-inject-secret-config.yaml: "secret/data/bot"
    vault.hashicorp.com/agent-inject-refresh-interval-config: "300s"
    # vault.hashicorp.com/agent-inject-command-config: "nginx -s reload"
    vault.hashicorp.com/agent-inject-template-config.yaml: |
      {{- with secret "secret/data/bot" -}}
      {{ .Data.data | toYAML }}
      {{- end }}

    # vault.hashicorp.com/agent-inject-template-config.yaml: |
    #   {{- with secret "secret/data/bot" -}}
    #   host: {{ .Data.data.host }}
    #   port: {{ .Data.data.port }}
    #   database: {{ .Data.data.database }}
    #   username: {{ .Data.data.username }}
    #   password: {{ .Data.data.password }}
    #   sslmode: {{ .Data.data.sslmode }}
    #   {{- end }}
spec:
  serviceAccountName: app
  restartPolicy: Never
  containers:
    - name: alpine
      image: alpine:3.24
      command:
        - /bin/sh
        - -c
      args:
        - |
          echo "Secret file:"
          cat /opt/config/config.yaml
          sleep 3600
```

注释说明

| 注解                                     | 作用                                        |
| ---------------------------------------- | ------------------------------------------- |
| `agent-inject: "true"`                   | 启用注入                                    |
| `role: "app"`                            | 指定 Vault Kubernetes 认证角色              |
| `agent-inject-secret-<文件名>`           | 指定 Vault 密钥路径，文件名即渲染后的文件名 |
| `agent-inject-template-<文件名>`         | 自定义 Go 模板，控制输出格式                |
| `template-static-secret-render-interval` | KV v2 静态密钥的刷新间隔                    |
| command                                  |                                             |

command：文件更新后自动执行的重载命令，让应用重新加载配置。对于 Spring Boot 应用，可以是 `curl -X POST http://localhost:8080/actuator/refresh`

**注意**：注解必须写在 Pod 模板的 `metadata.annotations` 下，而不是 Deployment 顶层。这是最常见的配置错误。

#### 2、验证

```bash
kubectl logs -f app-xxxxx -n app
```

### 五、go应用代码

Go 应用只需读取 `/vault/secrets/app-config.env`

```bash
package main

import (
	"bufio"
	"fmt"
	"os"
	"strings"
)

func loadEnvFile(path string) (map[string]string, error) {
	f, err := os.Open(path)
	if err != nil {
		return nil, fmt.Errorf("open config file: %w", err)
	}
	defer f.Close()

	env := make(map[string]string)
	scanner := bufio.NewScanner(f)
	for scanner.Scan() {
		line := strings.TrimSpace(scanner.Text())
		if line == "" || strings.HasPrefix(line, "#") {
			continue
		}
		parts := strings.SplitN(line, "=", 2)
		if len(parts) != 2 {
			continue
		}
		env[strings.TrimSpace(parts[0])] = strings.TrimSpace(parts[1])
	}
	if err := scanner.Err(); err != nil {
		return nil, err
	}
	return env, nil
}

func main() {
	env, err := loadEnvFile("/vault/secrets/app-config.env")
	if err != nil {
		panic(err)
	}

	dbHost := env["DB_HOST"]
	dbUser := env["DB_USER"]
	dbPassword := env["DB_PASSWORD"]

	fmt.Printf("Connecting to %s as %s\n", dbHost, dbUser)
	_ = dbPassword
	// 后续使用 dbPassword 建立数据库连接...
}
```

**关键点**：文件路径是 `/vault/secrets/`，这是 Injector 默认的密钥卷挂载路径。文件名由注解中 `agent-inject-secret-` 后的字符串决定。

### 六、注意事项

#### 1、Vault 地址解析

若 Vault 运行在 k3s 集群内（`vault` 命名空间），Injector 注入的 Agent 默认通过环境变量 `VAULT_ADDR` 连接。若 Vault 在集群外，需在 Deployment 注解中显式指定：

```text
vault.hashicorp.com/service: "https://vault.internal:8200"
```

#### 2、tls配置

若 Vault 使用自签名证书，需将 CA 证书以 Secret 形式挂载，并通过注解指定：

```text
vault.hashicorp.com/ca-cert: "/vault/tls/ca.crt"
vault.hashicorp.com/tls-secret: "vault-tls"
```

`vault-tls` Secret 需包含 `ca.crt` 文件。生产环境**不要**使用 `tls-skip-verify`。

#### 3、资源限制

Injector 注入的 sidecar 容器会持续运行并刷新密钥，建议为 Go 应用 Pod 预留少量额外资源（如 `requests.cpu: 50m`、`requests.memory: 64Mi`）以容纳 Agent 容器。

### 七、常见问题排查

| 现象                                  | 可能原因                           | 排查方向                                                  |
| ------------------------------------- | ---------------------------------- | --------------------------------------------------------- |
| Pod 未注入 sidecar                    | 注解写在了 Deployment 顶层         | 检查注解是否在 `spec.template.metadata.annotations` 下    |
| Pod 启动失败，`vault-agent-init` 报错 | ServiceAccount 与 Vault 角色不匹配 | 检查 `bound_service_account_names` 与 Pod 实际 SA 名称    |
| 密钥文件为空或路径不存在              | 模板路径错误（KV v1 vs v2）        | KV v2 必须用 `secret/data/路径`，取值用 `.Data.data.字段` |
| 应用读不到新密钥                      | 静态密钥渲染间隔未到               | 调整 `template-static-secret-render-interval`             |
| Injector 无响应                       | webhook 证书问题或网络不通         | 检查 `kubectl logs -n vault deploy/vault-agent-injector`  |

**调试命令**：

bash

```text
# 查看 init 容器日志（认证失败时最有价值）
kubectl logs deploy/go-app -c vault-agent-init

# 查看 sidecar 日志（密钥刷新问题）
kubectl logs deploy/go-app -c vault-agent

# 检查 Pod 事件
kubectl describe pod -l app=go-app
```

### 八、自定义挂载路径

配置挂在到 /opt/config/config.json

需要特别注意：**将 `secret-volume-path` 设为 `/opt/config` 会导致该目录被卷挂载完全覆盖**。如果镜像中 `/opt/config` 下原本有文件，它们会“消失”。你要求的文件名是 `config.json`，因此需要配合文件名注解来精确控制

```yaml
annotations:
  vault.hashicorp.com/agent-inject: "true"
  vault.hashicorp.com/role: "go-app"
  vault.hashicorp.com/agent-inject-secret-config.json: "secret/data/go-app/config"
  vault.hashicorp.com/agent-inject-template-config.json: |
    {{- with secret "secret/data/go-app/config" -}}
    {
      "db_host": "{{ .Data.data.db_host }}",
      "db_user": "{{ .Data.data.db_user }}",
      "db_password": "{{ .Data.data.db_password }}"
    }
    {{- end }}
  vault.hashicorp.com/secret-volume-path: "/opt/config"
```

