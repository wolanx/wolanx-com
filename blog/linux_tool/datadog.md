---
title: datadog 配置
date: 2026-12-08
tags: [linux]
---

## k8s service

- doc https://docs.datadoghq.com/containers/cluster_agent/endpointschecks/?tab=helm&site=eu#configuration-from-kubernetes-service-annotations

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-ingress-metrics
  namespace: kube-system
  labels:
    app: ingress-nginx
  annotations:
    ad.datadoghq.com/endpoints.checks: |
      {
        "nginx_ingress_controller": {
          "init_config": {},
          "instances": [{
            "prometheus_url": "http://nginx-ingress-metrics.kube-system.svc.cluster.local:10254/metrics",
            "collect_nginx_histograms": true
          }]
        }
      }
spec:
  clusterIP: None          # Headless，直接解析到 Pod IP，省一层 kube-proxy
  selector:
    app: ingress-nginx     # 确认和 Controller Pod 的 label 一致
  ports:
    - name: metrics
      port: 10254
      targetPort: 10254
      protocol: TCP
```

## debug

- 坑
    - agent status | grep -A 5 -iE "AutoDis|nginx|prometheus|10254"
    - datadog agent 是 daemonset 的，nginx 不是，需要确保在一个 host 上

```shell
mkdir -p /etc/datadog-agent/conf.d/nginx_ingress_controller.d

cat > /etc/datadog-agent/conf.d/nginx_ingress_controller.d/conf.yaml <<EOF
instances:
  - prometheus_url: "http://nginx-ingress-metrics.kube-system.svc.cluster.local:10254/metrics"
    collect_nginx_histograms: true
EOF

agent check nginx_ingress_controller
```

## datadog config

```text
https://app.datadoghq.eu/metric/explorer
avg:nginx_ingress.controller.request.duration.sum{env:d,service:svc-gimc,path:/api/}.rollup(avg, 60)
avg:nginx_ingress.controller.request.duration.count{env:d,service:svc-gimc,path:/api/}.rollup(avg, 60)
(a / b) * 1000
```
