# ============================================================
# 1. Deployment - 定义微服务的部署配置
# ============================================================
apiVersion: apps/v1
kind: Deployment
metadata:
  # ------------------------------------------------------------
  # Deployment 元数据
  # ------------------------------------------------------------
  name: app_cus                    # 资源名称，kubectl get deployment 显示的名称
  namespace: production                 # 命名空间，用于环境隔离
  labels:                               # Deployment 的标签，用于 kubectl 查询和筛选
    app: app_cus                   # 应用名称标签
    app.kubernetes.io/name: app_cus
    app.kubernetes.io/instance: app_cus-prod
    app.kubernetes.io/version: "2.0.4"
    app.kubernetes.io/component: backend
    app.kubernetes.io/part-of: dns-system
    app.kubernetes.io/managed-by: helm
  annotations:                          # Deployment 级别注解（非 Pod 注解）
    description: "Task manager microservice"
    owner: "platform-team"
spec:
  # ------------------------------------------------------------
  # 副本和更新策略
  # ------------------------------------------------------------
  replicas: 3                           # Pod 副本数，生产环境建议 >= 2
  revisionHistoryLimit: 10              # 保留的历史版本数量，用于回滚

  strategy:                             # 更新策略
    type: RollingUpdate                 # 滚动更新（默认），另一种是 Recreate
    rollingUpdate:
      maxSurge: 25%                     # 更新时最多超出期望副本数的 25%
      maxUnavailable: 25%               # 更新时最多不可用副本数的 25%

  # ------------------------------------------------------------
  # Pod 选择器 - Deployment 如何识别它管理的 Pod
  # ------------------------------------------------------------
  selector:
    matchLabels:                        # 必须与 spec.template.metadata.labels 匹配
      app: app_cus
      app.kubernetes.io/name: app_cus
      app.kubernetes.io/instance: app_cus-prod

  # ------------------------------------------------------------
  # Pod 模板 - 定义 Pod 的配置
  # ------------------------------------------------------------
  template:
    metadata:
      # --------------------------------------------------------
      # Pod 元数据 - 应用到每个 Pod 实例
      # --------------------------------------------------------
      labels:                           # Pod 标签，必须包含 selector.matchLabels 的所有标签
        app: app_cus
        app.kubernetes.io/name: app_cus
        app.kubernetes.io/instance: app_cus-prod
        app.kubernetes.io/version: "2.0.4"
        app.kubernetes.io/component: backend
        app.kubernetes.io/part-of: dns-system

      annotations:                      # Pod 注解，用于各种控制器和工具
        # ---- Prometheus 监控配置 ----
        prometheus.io/scrape: "true"    # 启用 Prometheus 自动发现
        prometheus.io/port: "8000"      # 指标暴露端口
        prometheus.io/path: "/metrics"  # 指标路径

        # ---- Istio 服务网格配置 ----
        sidecar.istio.io/inject: "true" # 启用 Istio Sidecar 注入
        sidecar.istio.io/proxyCPU: "100m"
        sidecar.istio.io/proxyMemory: "128Mi"

        # ---- 其他注解 ----
        co.elastic.logs/enabled: "true" # Elastic 日志采集
        vault.hashicorp.com/agent-inject: "false"

    spec:
      # --------------------------------------------------------
      # 调度配置
      # --------------------------------------------------------
      serviceAccountName: app_cus  # 使用的 ServiceAccount
      automountServiceAccountToken: false  # 不自动挂载 SA Token（安全最佳实践）
      
      terminationGracePeriodSeconds: 30 # Pod 终止前的优雅等待时间（秒）

      # ---- 节点选择 ----
      nodeSelector:                     # 简单的节点选择
        kubernetes.io/os: linux
        node-type: worker

      # ---- 亲和性配置 ----
      affinity:
        podAntiAffinity:                # Pod 反亲和性：避免同一应用的 Pod 调度到同一节点
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: app_cus
                topologyKey: kubernetes.io/hostname

        nodeAffinity:                   # 节点亲和性：优先调度到特定节点
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 50
              preference:
                matchExpressions:
                  - key: node-type
                    operator: In
                    values:
                      - high-memory

      # ---- 容忍度 ----
      tolerations:                      # 允许调度到带有特定污点的节点
        - key: "dedicated"
          operator: "Equal"
          value: "backend"
          effect: "NoSchedule"

      # ---- 拓扑分布约束 ----
      topologySpreadConstraints:        # 跨可用区均匀分布 Pod
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: app_cus

      # --------------------------------------------------------
      # 安全上下文 - Pod 级别
      # --------------------------------------------------------
      securityContext:
        runAsNonRoot: true              # 禁止以 root 用户运行
        runAsUser: 1000                 # 运行用户 UID
        runAsGroup: 1000                # 运行用户组 GID
        fsGroup: 1000                   # 文件系统组 GID
        seccompProfile:
          type: RuntimeDefault

      # --------------------------------------------------------
      # 初始化容器
      # --------------------------------------------------------
      initContainers:
        - name: wait-for-db             # 等待数据库就绪
          image: busybox:1.35
          command: ['sh', '-c', 'until nc -z postgres 5432; do echo waiting for db; sleep 2; done;']

      # --------------------------------------------------------
      # 主容器定义
      # --------------------------------------------------------
      containers:
        - name: app_cus            # 容器名称，kube_pod_container_info 的 container 字段
          image: hub.dns.360.cn/dns/app_cus:v2.0.0
          imagePullPolicy: IfNotPresent # 镜像拉取策略：Always, IfNotPresent, Never

          # ---- 容器安全上下文 ----
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL

          # ---- 启动命令 ----
          command: []                   # 覆盖 ENTRYPOINT（通常不设置）
          args:                         # 覆盖 CMD
            - server
            - --config
            - /etc/config/config.yaml

          # ---- 环境变量 ----
          env:
            # 直接设置的环境变量
            - name: APP_ENV
              value: "production"

            # 从 ConfigMap 获取
            - name: LOG_LEVEL
              valueFrom:
                configMapKeyRef:
                  name: app_cus-config
                  key: log_level

            # 从 Secret 获取
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app_cus-secrets
                  key: db-password

            # 从 Pod 元数据获取
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: POD_NAMESPACE
              valueFrom:
                fieldRef:
                  fieldPath: metadata.namespace
            - name: POD_IP
              valueFrom:
                fieldRef:
                  fieldPath: status.podIP
            - name: NODE_NAME
              valueFrom:
                fieldRef:
                  fieldPath: spec.nodeName

          # 从 ConfigMap/Secret 批量加载环境变量
          envFrom:
            - configMapRef:
                name: app_cus-env
            - secretRef:
                name: app_cus-secrets

          # ---- 端口定义 ----
          ports:
            - name: http                # 端口名称，Service 通过名称引用
              containerPort: 8000       # 容器内端口
              protocol: TCP
            - name: grpc
              containerPort: 9000
              protocol: TCP
            - name: metrics             # 可选：单独的指标端口
              containerPort: 9090
              protocol: TCP

          # ---- 资源配置 ----
          resources:
            requests:                   # 请求的最小资源量
              cpu: "100m"               # 0.1 CPU 核心
              memory: "256Mi"           # 256 MiB 内存
            limits:                     # 资源上限
              cpu: "500m"               # 0.5 CPU 核心
              memory: "512Mi"           # 512 MiB 内存

          # ---- 健康检查 ----
          # 存活探针：失败则重启容器
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            initialDelaySeconds: 30     # 容器启动后等待时间
            periodSeconds: 10           # 检查间隔
            timeoutSeconds: 5           # 超时时间
            failureThreshold: 3         # 连续失败次数后重启
            successThreshold: 1         # 成功 1 次即认为健康

          # 就绪探针：失败则从 Service 摘除
          readinessProbe:
            httpGet:
              path: /ready
              port: http
            initialDelaySeconds: 5
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 3
            successThreshold: 1

          # 启动探针：容器启动期间的检查
          startupProbe:
            httpGet:
              path: /healthz
              port: http
            initialDelaySeconds: 0
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 30        # 最多等待 300 秒（30 * 10）

          # ---- 卷挂载 ----
          volumeMounts:
            - name: config
              mountPath: /etc/config    # 配置文件目录
              readOnly: true
            - name: secrets
              mountPath: /etc/secrets   # 密钥目录
              readOnly: true
            - name: tmp
              mountPath: /tmp           # 临时目录（readOnlyRootFilesystem 时需要）
            - name: logs
              mountPath: /var/log/app   # 日志目录

      # --------------------------------------------------------
      # 卷定义
      # --------------------------------------------------------
      volumes:
        - name: config
          configMap:
            name: app_cus-config
            defaultMode: 0400           # 文件权限：只读
            optional: false

        - name: secrets
          secret:
            secretName: app_cus-secrets
            defaultMode: 0400

        - name: tmp
          emptyDir: {}                  # 临时存储，Pod 删除时清除

        - name: logs
          emptyDir:
            sizeLimit: 1Gi              # 限制大小

      # ---- 镜像拉取密钥 ----
      imagePullSecrets:
        - name: registry-credentials

---
# ============================================================
# 2. Service - 暴露微服务
# ============================================================
apiVersion: v1
kind: Service
metadata:
  name: app_cus
  namespace: production
  labels:
    app: app_cus
    app.kubernetes.io/name: app_cus
    app.kubernetes.io/instance: app_cus-prod
  annotations:
    # ---- 云厂商负载均衡器配置（如果 type 是 LoadBalancer）----
    # service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    # service.beta.kubernetes.io/azure-load-balancer-internal: "true"
spec:
  type: ClusterIP                       # 服务类型：ClusterIP, NodePort, LoadBalancer, ExternalName
  
  # ---- 端口映射 ----
  ports:
    - name: http
      port: 8000                        # Service 暴露的端口
      targetPort: http                  # 目标端口（可以是端口号或名称）
      protocol: TCP
    - name: grpc
      port: 9000
      targetPort: grpc
      protocol: TCP

  # ---- Pod 选择器 ----
  selector:                             # 选择哪些 Pod 作为后端
    app: app_cus
    app.kubernetes.io/name: app_cus
    app.kubernetes.io/instance: app_cus-prod

  sessionAffinity: None                 # 会话亲和性：None 或 ClientIP

---
# ============================================================
# 3. ConfigMap - 配置管理
# ============================================================
apiVersion: v1
kind: ConfigMap
metadata:
  name: app_cus-config
  namespace: production
  labels:
    app: app_cus
data:
  # ---- 键值对形式 ----
  log_level: "info"
  app_env: "production"

  # ---- 配置文件形式 ----
  config.yaml: |
    server:
      app_type: SAAS
      http:
        addr: 0.0.0.0:8000
        timeout: 30s
      grpc:
        addr: 0.0.0.0:9000
        timeout: 30s
      log_level: info
    postgres:
      host: postgres.database.svc.cluster.local
      port: 5432
      db: pvs

---
# ============================================================
# 4. Secret - 敏感信息管理
# ============================================================
apiVersion: v1
kind: Secret
metadata:
  name: app_cus-secrets
  namespace: production
  labels:
    app: app_cus
type: Opaque
stringData:                             # 明文形式（会自动 base64 编码）
  db-password: "your-secure-password"
  api-key: "your-api-key"
# 或者使用 data（需要手动 base64 编码）
# data:
#   db-password: eW91ci1zZWN1cmUtcGFzc3dvcmQ=

---
# ============================================================
# 5. ServiceAccount - 服务账户
# ============================================================
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app_cus
  namespace: production
  labels:
    app: app_cus
  annotations:
    # ---- AWS IAM Role for Service Accounts (IRSA) ----
    # eks.amazonaws.com/role-arn: arn:aws:iam::123456789:role/app_cus
automountServiceAccountToken: false

---
# ============================================================
# 6. ServiceMonitor - Prometheus 监控配置（Prometheus Operator）
# ============================================================
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: app_cus
  namespace: production
  labels:
    app: app_cus
    release: prometheus                 # 必须匹配 Prometheus Operator 的 serviceMonitorSelector
spec:
  jobLabel: app                         # 用作 Prometheus job 标签的字段

  # ---- Service 选择器 ----
  selector:
    matchLabels:
      app: app_cus
      app.kubernetes.io/name: app_cus

  # ---- 命名空间选择器 ----
  namespaceSelector:
    matchNames:
      - production

  # ---- 端点配置 ----
  endpoints:
    - port: http                        # Service 端口名称
      path: /metrics                    # 指标路径
      interval: 30s                     # 采集间隔
      scrapeTimeout: 10s                # 采集超时
      honorLabels: false

      # ---- 标签重写 ----
      relabelings:
        - sourceLabels: [__meta_kubernetes_pod_name]
          targetLabel: pod
        - sourceLabels: [__meta_kubernetes_namespace]
          targetLabel: namespace

      # ---- 指标重写 ----
      metricRelabelings:
        - sourceLabels: [__name__]
          regex: "go_.*"
          action: drop                  # 丢弃 Go 运行时指标

---
# ============================================================
# 7. HorizontalPodAutoscaler - 自动伸缩
# ============================================================
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: app_cus
  namespace: production
  labels:
    app: app_cus
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: app_cus

  minReplicas: 2                        # 最小副本数
  maxReplicas: 10                       # 最大副本数

  metrics:
    # ---- CPU 利用率 ----
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70        # 目标 CPU 使用率 70%

    # ---- 内存利用率 ----
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80

    # ---- 自定义指标（需要 Prometheus Adapter）----
    # - type: Pods
    #   pods:
    #     metric:
    #       name: http_requests_per_second
    #     target:
    #       type: AverageValue
    #       averageValue: "1000"

  behavior:                             # 伸缩行为配置
    scaleDown:
      stabilizationWindowSeconds: 300   # 缩容稳定窗口：5分钟
      policies:
        - type: Percent
          value: 50                     # 每次最多缩容 50%
          periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0     # 扩容无稳定窗口
      policies:
        - type: Percent
          value: 100                    # 每次最多扩容 100%
          periodSeconds: 60
        - type: Pods
          value: 4                      # 每次最多扩容 4 个 Pod
          periodSeconds: 60
      selectPolicy: Max                 # 选择扩容最多的策略

---
# ============================================================
# 8. PodDisruptionBudget - Pod 中断预算
# ============================================================
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: app_cus
  namespace: production
  labels:
    app: app_cus
spec:
  # 至少保持 1 个 Pod 可用（minAvailable 和 maxUnavailable 二选一）
  minAvailable: 1
  # maxUnavailable: 1

  selector:
    matchLabels:
      app: app_cus
      app.kubernetes.io/name: app_cus

---
# ============================================================
# 9. Ingress - 外部访问入口
# ============================================================
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app_cus
  namespace: production
  labels:
    app: app_cus
  annotations:
    # ---- Nginx Ingress Controller ----
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "100m"

    # ---- TLS 配置 ----
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx

  tls:
    - hosts:
        - app_cus.example.com
      secretName: app_cus-tls

  rules:
    - host: app_cus.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app_cus
                port:
                  number: 8000

---
# ============================================================
# 10. NetworkPolicy - 网络策略
# ============================================================
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: app_cus
  namespace: production
  labels:
    app: app_cus
spec:
  podSelector:
    matchLabels:
      app: app_cus

  policyTypes:
    - Ingress
    - Egress

  ingress:
    # 允许来自同命名空间的流量
    - from:
        - namespaceSelector:
            matchLabels:
              name: production
      ports:
        - protocol: TCP
          port: 8000
        - protocol: TCP
          port: 9000

    # 允许 Prometheus 采集
    - from:
        - namespaceSelector:
            matchLabels:
              name: monitoring
      ports:
        - protocol: TCP
          port: 8000

  egress:
    # 允许访问数据库
    - to:
        - namespaceSelector:
            matchLabels:
              name: database
      ports:
        - protocol: TCP
          port: 5432

    # 允许 DNS 查询
    - to:
        - namespaceSelector: {}
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
