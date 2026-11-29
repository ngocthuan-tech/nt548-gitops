# nt548-gitops

Trạng thái mong muốn của cluster EKS cho đồ án NT548. **ArgoCD đọc repo này và tự đồng bộ lên cluster.**

```
apps/root.yaml                 app-of-apps: đọc mọi Application trong apps/children/
apps/children/microservices.yaml   → thư mục microservices/ (Thuận)
apps/children/monitoring*.yaml     → kube-prometheus-stack + dashboard (TV3)
microservices/                 Kustomize: redis, api, frontend
  kustomization.yaml           ← CI tự sửa image tag ở đây sau mỗi lần push main
monitoring/dashboards/         ConfigMap dashboard Grafana (TV3)
```

Quy tắc: **không ai `kubectl apply` tay lên cluster.** Muốn thay đổi → sửa file ở đây → commit → ArgoCD tự áp dụng.
