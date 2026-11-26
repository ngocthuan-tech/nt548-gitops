# Hướng dẫn gói 2: Hạ tầng + CI/CD + GitOps

Gói này có 2 thư mục:
- `vao-repo-app/`: các file **chép vào repo đồ án** (giữ nguyên đường dẫn thư mục).
- `nt548-gitops/`: **repo mới** `ngocthuan-tech/nt548-gitops`.

Thứ tự làm: **A → B → C** (hôm nay, không tốn tiền) → **D → E → F** (một phiên AWS, khoảng 2 giờ).

---

## A. Dọn PR cũ (1 phút)
Mở Pull Request #1 trên GitHub → kéo xuống cuối → **Close pull request** → **Delete branch**.

## B. Commit hạ tầng CloudFormation (đọc tới đâu commit tới đó)
1. Trong VS Code, mở Terminal và chạy `git pull` để lấy bản mới nhất.
2. Tạo nhánh: bấm tên nhánh `main` ở góc trái dưới → **Create new branch** → gõ `feat/infra-cloudformation`.
3. Chép **thư mục** `vao-repo-app/infra` vào repo (ghi đè), xóa file `infra/cloudformation/.gitkeep`.
4. Commit **từng file một**, mỗi file đọc hiểu xong mới commit. Dùng Source Control (`Ctrl+Shift+G`), bấm **+** cạnh đúng file, gõ message rồi **Commit**:

   | Thứ tự | File | Message gợi ý |
   |---|---|---|
   | 1 | `infra/cloudformation/network.yaml` | `feat(infra): VPC 2 AZ, public/private subnet, NAT, S3 endpoint` |
   | 2 | `infra/cloudformation/iam.yaml` | `feat(infra): IAM role cho EKS, node va GitHub OIDC` |
   | 3 | `infra/cloudformation/ecr.yaml` | `feat(infra): ECR repo frontend, api` |
   | 4 | `infra/cloudformation/eks.yaml` | `feat(infra): EKS cluster va node group private subnet` |
   | 5 | `infra/README.md` | `docs(infra): so do mang va ly do thiet ke` |

5. Chép `vao-repo-app/scripts/deploy-infra.sh` và `destroy-infra.sh` vào `scripts/` (xóa `scripts/.gitkeep`). Commit: `feat(scripts): script dung va xoa ha tang`.
6. Bấm **Publish Branch**. Lên GitHub bấm **Compare & pull request** → **Create pull request** → chờ CI xanh → **Merge pull request**.

## C. Tạo repo `nt548-gitops` + token cho CI
1. Trên GitHub: **New repository** → tên `nt548-gitops` → **Public** → không tích thêm gì → Create.
2. Chép thư mục `nt548-gitops/` ra một chỗ riêng (**không** để bên trong repo đồ án). Mở bằng VS Code, rồi trong Terminal chạy:
   ```bash
   git init -b main
   git add .
   git commit -m "feat: manifest microservices va ArgoCD app-of-apps"
   git remote add origin https://github.com/ngocthuan-tech/nt548-gitops.git
   git push -u origin main
   ```
3. **Tạo token cho CI** (để CI được ghi vào repo gitops): GitHub → avatar → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**
   - Expiration: 30 ngày
   - Repository access: **Only select repositories** → chọn `nt548-gitops`
   - Permissions → Repository permissions → **Contents: Read and write**
   - Generate rồi copy token (chỉ hiện 1 lần).
4. Vào repo đồ án → **Settings → Secrets and variables → Actions**:
   - Tab **Secrets** → New repository secret → `GITOPS_TOKEN` = token vừa copy.
   - (`AWS_ROLE_ARN` và `ECR_REGISTRY` thêm ở bước D, sau khi dựng hạ tầng.)

---

## D. Dựng hạ tầng (BẮT ĐẦU TÍNH TIỀN ~$0.30/giờ)
1. Cấu hình profile cho `a-admins` (chỉ làm 1 lần): `aws configure --profile nt548-admin`, region `ap-southeast-1`.
2. Kiểm tra IAM → **Identity providers**: đã có `token.actions.githubusercontent.com` chưa?
   - **Chưa có:** chạy bình thường.
   - **Đã có:** copy ARN của provider đó, rồi thêm `CREATE_OIDC=false OIDC_ARN=<ARN>` vào trước lệnh ở bước 3.
3. Mở **Git Bash** trong thư mục repo đồ án:
   ```bash
   export AWS_PROFILE=nt548-admin
   ./scripts/deploy-infra.sh
   ```
   Chờ khoảng 25–30 phút. **Đúng khi:** cuối cùng hiện 2 node `Ready`, kèm 2 giá trị `AWS_ROLE_ARN` và `ECR_REGISTRY`.
4. Thêm vào GitHub (repo đồ án → Settings → Secrets and variables → Actions):
   - Tab **Secrets**: `AWS_ROLE_ARN` = giá trị script in ra.
   - Tab **Variables**: `ECR_REGISTRY` = giá trị script in ra.
5. Chụp ảnh: CloudFormation (4 stack CREATE_COMPLETE), `kubectl get nodes`.

## E. Bật CI/CD → ECR → GitOps
1. Trong VS Code (repo đồ án): `git checkout main && git pull`, tạo nhánh `feat/cicd-gitops`.
2. Chép từ `vao-repo-app/` vào repo (ghi đè):
   - `services/api/Dockerfile`, `services/frontend/Dockerfile`: thêm phiên bản (commit SHA) vào image.
   - `.github/workflows/ci.yml`: bật push ECR qua OIDC và job `update-gitops`.
   - `scripts/bootstrap-argocd.sh`
3. Commit từng nhóm:
   - `feat(app): gan APP_VERSION = commit SHA vao image` (2 Dockerfile)
   - `ci: push image len ECR qua OIDC va cap nhat repo gitops` (ci.yml)
   - `feat(scripts): cai ArgoCD va app-of-apps` (bootstrap-argocd.sh)
4. Publish Branch → tạo PR → CI xanh → **Merge**.
5. Merge xong, pipeline chạy trên `main`. Vào tab Actions và kiểm tra:
   - `build-scan-push` có bước **Push image lên ECR** màu xanh.
   - `update-gitops` xanh, và repo `nt548-gitops` có commit mới `deploy: frontend, api -> xxxxxxx` do **github-actions[bot]** tạo.
6. Chụp ảnh: pipeline xanh, ECR có image, commit của bot trong repo gitops.

## F. Cài ArgoCD → app chạy trên EKS → demo GitOps
1. Trong Git Bash:
   ```bash
   ./scripts/bootstrap-argocd.sh
   kubectl get applications -n argocd     # root, microservices: Synced + Healthy
   kubectl get pods -n app                # 5 Pod Running (2 frontend, 2 api, 1 redis)
   kubectl get svc frontend -n app        # cột EXTERNAL-IP là địa chỉ Load Balancer
   ```
   Lưu lại mật khẩu Grafana mà script in ra để gửi riêng cho TV3.
2. Mở `http://<EXTERNAL-IP>` (chờ 2–3 phút cho DNS). **Đúng khi:** thấy số lượt truy cập, và phiên bản là commit SHA.
3. **Demo GitOps:** sửa tiêu đề trong `services/frontend/app.py` (ví dụ thêm chữ "v2"), commit qua PR rồi merge. Chờ khoảng 3–5 phút, F5 trang: phiên bản đổi sang SHA mới. **Không chạy lệnh nào trên cluster.** Chụp ảnh trước và sau.
4. Mở giao diện ArgoCD theo lệnh script in ra, chụp ảnh cây Application.
5. **Kết thúc phiên:** `./scripts/destroy-infra.sh`. Phải thấy các dòng kiểm tra cuối cùng đều là 0.
