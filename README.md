# nt548-gitops

Trạng thái mong muốn của cluster EKS cho đồ án NT548. **ArgoCD đọc repo này và tự đồng bộ lên cluster.**

```
apps/root.yaml                     app-of-apps: đọc mọi Application trong apps/children/
apps/children/microservices.yaml   → thư mục microservices/
apps/children/monitoring*.yaml     → kube-prometheus-stack + dashboard (TV3)
microservices/
  online-boutique.yaml             manifest gốc Online Boutique v0.10.7 (giữ nguyên, không sửa)
  kustomization.yaml               ← tùy chỉnh: namespace "app"; CI tự sửa phần images
monitoring/dashboards/             ConfigMap dashboard Grafana (TV3)
```

## Ứng dụng

[Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo) của Google (Apache License 2.0): cửa hàng trực tuyến gồm 11 microservice + Redis.

- `frontend` và `recommendationservice`: nhóm **build từ mã nguồn** trong repo đồ án, qua pipeline DevSecOps, lưu ở ECR. CI tự ghi image tag mới vào `microservices/kustomization.yaml`.
- Các service còn lại: dùng **image gốc đã ghim phiên bản v0.10.7**.
- Truy cập: Service `frontend-external` (LoadBalancer) → `kubectl get svc frontend-external -n app`.

Quy tắc: **không ai `kubectl apply` tay lên cluster.** Muốn thay đổi → sửa file ở đây → commit → ArgoCD tự áp dụng.
