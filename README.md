# odoo-devsecops-platform

## Repository Structure

```text
.
├── ansible/                              # Cài đặt và cấu hình hạ tầng cụm
│   ├── ansible.cfg
│   ├── inventory/
│   │   ├── hosts.ini.example
│   │   └── group_vars/
│   │       └── all.yml
│   └── playbooks/
│       ├── 01-setup-squid-proxy.yml      # Squid Proxy
│       ├── 02-install-rke2.yml           # RKE2 và Cilium
│       └── 03-install-longhorn.yml       # Longhorn Persistent Storage
├── k8s-resources/                        # Tài nguyên triển khai trên Kubernetes
│   ├── charts/                           # Helm chart gốc tải về để tham khảo cục bộ; .gitignore bỏ qua
│   ├── cicd/                             # Jenkins & SonarQube Helm values
│   │   ├── jenkins/
│   │   │   └── values.yaml
│   │   └── sonarqube/
│   │       └── values.yaml
│   ├── monitoring/
│   │   └── kube-prometheus-stack/
│   │       ├── values.yaml
│   │       └── secrets.example.yaml
│   └── argocd/                           # Định hướng mở rộng
├── local-scripts/                         # Script hỗ trợ chạy cục bộ
│   └── sync-ip.sh.example                 # Đồng bộ IP và làm mới chứng chỉ RKE2
└── README.md
```

- `ansible/` quản lý cài đặt hạ tầng và các dịch vụ nền của cụm: Squid Proxy, RKE2/Cilium và Longhorn.
- `k8s-resources/` chứa cấu hình/tài nguyên triển khai trên Kubernetes; ứng dụng Odoo được quản lý trong repository riêng. Thư mục `charts/` dành cho các Helm chart gốc tải về để tham khảo cục bộ và được `.gitignore` bỏ qua; `monitoring/kube-prometheus-stack/` chứa values và Secret mẫu.

## Lưu ý cấu hình `hosts.ini`, Bảo mật & Mở rộng quy mô (Scaling)

Trước khi chạy playbook, tạo inventory cục bộ từ file mẫu rồi thay các placeholder bằng địa chỉ IP hiện tại của EC2:

```bash
cp ansible/inventory/hosts.ini.example ansible/inventory/hosts.ini
```

Điền IP thật chỉ vào `ansible/inventory/hosts.ini`. File `hosts.ini` được `.gitignore` bỏ qua; chỉ commit file mẫu `hosts.ini.example`, không commit inventory chứa địa chỉ hạ tầng thật. Nếu inventory thật từng được Git theo dõi trước đó, `.gitignore` không tự ngừng theo dõi file đó — cần xác nhận trạng thái trước khi push.

### Bảo mật truy cập và Secrets

- Nếu không dùng Elastic IP, cập nhật `<CONTROLLER_PUBLIC_IP>` khi EC2 khởi động lại và public IP thay đổi.
- Giới hạn quyền private key bằng `chmod 400 ~/.ssh/keypair-rke2-cluster.pem`; tuyệt đối không commit private key lên GitHub.
- Chỉ dùng `secrets.example.yaml` làm mẫu; không điền hay lưu mật khẩu/token thật trong file này hoặc trong Git. Với Grafana, tạo Secret trực tiếp bằng CLI như hướng dẫn ở mục Triển khai kube-prometheus-stack. `.gitignore` chặn các file Secret riêng và giữ lại các file `*.example.yaml`/`*.example.yml` làm mẫu. Lưu ý `.gitignore` không tự bỏ theo dõi file đã được Git track trước đó; hãy kiểm tra các Secret từng được thêm vào repository trước khi push.

### Mở rộng quy mô

1. **Scale Worker (số lượng Worker Nodes):** Thêm hoặc xóa các dòng node trong nhóm `[workers]` của `hosts.ini`. Khi chạy lại các playbook tương ứng, node được khai báo đúng group và đáp ứng điều kiện mạng sẽ nhận cấu hình Squid Proxy, RKE2 Agent và phần chuẩn bị Longhorn; không cần sửa playbook hay `all.yml`. Longhorn sẽ quản lý các node đủ điều kiện trong cụm theo cấu hình của nó.
2. **Scale Controller (High Availability - HA):** Kiến trúc hiện tại hướng tới cụm đơn gồm `1 Controller`; controller mặc định có taint `NoSchedule`, nên workload thông thường được xếp lịch trên worker. Để chuyển sang HA với `3+ Controllers`, cần thiết kế Load Balancer (AWS NLB) phía trước các cổng `6443` và `9345`, đồng thời tách rõ logic khởi tạo controller đầu tiên (`controller_init`) khỏi logic để các controller tiếp theo tham gia cụm (`controller_join`). Đây là thay đổi kiến trúc, không chỉ là thêm host vào inventory hiện tại.
3. **Scale Cluster (nhiều cụm độc lập):** Tạo inventory riêng cho từng môi trường, ví dụ `ansible/inventory-dev/` và `ansible/inventory-prod/`, mỗi inventory chứa hosts và group vars tương ứng. Chạy playbook dùng chung với inventory được chọn qua `-i`, ví dụ từ thư mục `ansible/`:

   ```bash
   ansible-playbook -i inventory-dev/hosts.ini playbooks/02-install-rke2.yml
   ansible-playbook -i inventory-prod/hosts.ini playbooks/02-install-rke2.yml
   ```

   Cách này giữ nguyên mã nguồn trong `playbooks/` và tách dữ liệu cấu hình giữa các cụm.

## Đồng bộ Public IP và làm mới chứng chỉ RKE2

Với EC2 Controller không dùng Elastic IP, mỗi lần Stop/Start có thể làm thay đổi Public IP. Sau khi Controller khởi động, từ thư mục gốc repo, tạo bản script cục bộ, cấp quyền chạy và thực thi:

```bash
cp local-scripts/sync-ip.sh.example local-scripts/sync-ip.sh
chmod +x local-scripts/sync-ip.sh
./local-scripts/sync-ip.sh
```

Script lấy Public IP của đúng một EC2 đang chạy theo tag `Name`, cập nhật endpoint trong kubeconfig và `ansible/inventory/hosts.ini`, xóa Secret `k3s-serving`, cập nhật `tls-san` rồi xóa các serving cert cũ và khởi động lại `rke2-server`. Cần có AWS CLI với quyền đọc thông tin EC2, `kubectl`, SSH key và kubeconfig hợp lệ; máy Controller cần Python 3 và quyền `sudo` không tương tác. Có thể tùy biến các giá trị mặc định bằng biến môi trường, gồm `AWS_REGION`, `CONTROLLER_TAG_NAME`, `CONTROLLER_PRIVATE_IP`, `SSH_USER`, `SSH_KEY_PATH`, `KUBECONFIG_PATH` và `INVENTORY_PATH`.

Thao tác xóa cert và restart có thể làm Kubernetes API tạm gián đoạn. Chỉ chạy sau khi xác nhận tag AWS trỏ đúng Controller và kubeconfig/inventory là của cụm cần cập nhật. Script mẫu được giữ trong Git; bản tùy chỉnh `sync-ip.sh` bị `.gitignore` bỏ qua và không nên commit.

## Chặng 1: Cài đặt Squid Proxy bằng Ansible

Thư mục `ansible/` chứa inventory cho controller và hai worker cùng playbook cài đặt Squid trên controller, sau đó cấu hình proxy cho các worker. Worker nằm trong private subnet nên Ansible SSH tới worker thông qua `rke2-controller` bằng `ProxyCommand`; private key chỉ cần có trên máy WSL, không cần sao chép lên EC2.

### Điều kiện trước khi chạy

- Cập nhật các IP trong `ansible/inventory/hosts.ini` nếu địa chỉ EC2 thay đổi.
- Đảm bảo private key tồn tại tại `~/.ssh/keypair-rke2-cluster.pem` và có quyền truy cập phù hợp.
- Máy WSL có Ansible và có thể SSH tới controller; Security Group cần cho phép SSH từ máy WSL tới controller, SSH từ controller tới workers, và TCP `3128` từ workers tới controller.

### Kiểm tra kết nối và chạy playbook

Chạy các lệnh từ thư mục `ansible/`:

```bash
cd ansible
ansible all -m ping
ansible-playbook playbooks/01-setup-squid-proxy.yml
```

Playbook cài đặt và khởi động Squid trên controller, cho phép mạng `10.0.0.0/16` sử dụng proxy cổng `3128`, rồi cấu hình biến môi trường và APT proxy trên workers.

## Chặng 2: Cài đặt RKE2 với Cilium

Playbook `ansible/playbooks/02-install-rke2.yml` chuẩn bị các node, cài RKE2 server trên controller và cài RKE2 agent trên hai worker. Cilium được chọn làm CNI; Cilium Ingress Controller được bật qua `HelmChartConfig`. Playbook tắt các ingress đóng gói sẵn của RKE2 (`rke2-ingress-nginx` và `rke2-traefik`) để tránh có ingress controller mặc định chạy song song. Khi `rke2_version` để trống, installer chọn bản stable mới nhất; có thể pin phiên bản trong `ansible/inventory/group_vars/all.yml`.

### Điều kiện mạng và bảo mật

- Mở TCP `6443` trên Security Group của controller từ địa chỉ IP WSL để truy cập Kubernetes API/kubeconfig từ xa.
- Đảm bảo TCP `9345` từ workers tới controller được phép để worker đăng ký vào server; các node cũng cần lưu lượng mạng cần thiết cho Cilium (mặc định tunnel VXLAN dùng UDP `8472`).
- Biến `rke2_token` hiện được khai báo trong group vars theo yêu cầu của lab. Hãy thay bằng token ngẫu nhiên và lưu bằng Ansible Vault trước khi dùng ở môi trường chia sẻ/production.
- Playbook chỉ tắt swap cho phiên chạy hiện tại; cần bảo đảm swap không tự bật lại sau khi reboot nếu hệ điều hành hoặc cấu hình máy có bật swap.

### Cài đặt và xác minh

Chạy từ thư mục `ansible/` sau khi xác nhận địa chỉ IP trong inventory còn đúng và Chặng 1 đã hoàn tất:

```bash
ansible-playbook playbooks/02-install-rke2.yml
```

Playbook tải kubeconfig về `~/.kube/config`, thay endpoint `127.0.0.1` bằng public IP của controller và đặt quyền file `0600`. Cài `kubectl` trên WSL nếu chưa có, sau đó xác minh:

```bash
kubectl get nodes
kubectl get pods -n kube-system
```

Không chạy playbook Chặng 2 trên cụm đã khởi tạo với CNI khác; RKE2 không hỗ trợ đổi CNI trên cụm đang chạy.

## Chặng 3: Longhorn (Persistent Storage) và kube-prometheus-stack cơ bản

### Cài đặt Longhorn

Chạy playbook từ thư mục `ansible/` sau khi các node và kubeconfig đã sẵn sàng:

```bash
ansible-playbook playbooks/03-install-longhorn.yml
```

Playbook cài các gói phụ thuộc Longhorn và bật `iscsid` trên các node, sau đó triển khai Longhorn vào namespace `longhorn-system`. Số replica mặc định là `2`; StorageClass `longhorn` được đặt làm mặc định.

### Triển khai kube-prometheus-stack

Các lệnh sau chạy từ thư mục gốc của repository. Không điền mật khẩu thật vào `secrets.example.yaml` hoặc `values.yaml`; tạo Secret trực tiếp từ Bash bằng cách nhập mật khẩu ẩn. Đảm bảo không bật shell tracing (`set -x`) khi nhập secret:

```bash
kubectl create namespace monitoring
read -r -s -p "Grafana admin password: " GRAFANA_PASS
printf '\n'
kubectl create secret generic grafana-admin-secret \
  --namespace monitoring \
  --from-literal=admin-user=admin \
  --from-file=admin-password=<(printf "%s" "$GRAFANA_PASS")
unset GRAFANA_PASS
```

Cài chart phiên bản `96.2.2` từ Artifact Hub theo một trong hai cách:

**Cách 1 — Helm repository:** thêm repository, cập nhật metadata và tải chart đã giải nén vào `k8s-resources/charts/` để đối chiếu `values.yaml` gốc cục bộ. Thư mục này bị `.gitignore` bỏ qua; `helm repo update` có thể dùng sau này để làm mới metadata của repository.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm pull prometheus-community/kube-prometheus-stack \
  --version 96.2.2 \
  --untar \
  --untardir k8s-resources/charts
helm upgrade --install kube-prometheus-stack k8s-resources/charts/kube-prometheus-stack \
  --namespace monitoring \
  -f k8s-resources/monitoring/kube-prometheus-stack/values.yaml
```

**Cách 2 — OCI Registry:** cài trực tiếp từ OCI Registry, không cần tải chart vào repository:

```bash
helm upgrade --install kube-prometheus-stack oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack \
  --namespace monitoring \
  --version 96.2.2 \
  -f k8s-resources/monitoring/kube-prometheus-stack/values.yaml
```

Values cơ bản cấu hình PVC của Prometheus, Alertmanager và Grafana sử dụng StorageClass `longhorn`; Grafana đọc thông tin admin từ Secret `grafana-admin-secret`. Phạm vi này chưa cấu hình Ingress, TLS hoặc Alertmanager receiver.

## Chặng 4: Triển khai SonarQube & Jenkins bằng Helm trên RKE2

SonarQube và Jenkins được triển khai trực tiếp vào namespace `cicd` trên cụm RKE2 (dùng `StorageClass: longhorn` và `IngressClass: cilium`).

### 1. Cài đặt SonarQube

```bash
kubectl create namespace cicd
helm repo add sonarqube https://SonarSource.github.io/helm-chart-sonarqube
helm repo update
helm upgrade --install sonarqube sonarqube/sonarqube \
  --namespace cicd \
  -f k8s-resources/cicd/sonarqube/values.yaml \
  --wait --timeout 10m
```

### 2. Cài đặt Jenkins

```bash
helm repo add jenkins https://charts.jenkins.io
helm repo update
helm upgrade --install jenkins jenkins/jenkins \
  --namespace cicd \
  -f k8s-resources/cicd/jenkins/values.yaml \
  --wait --timeout 10m
```

Lấy mật khẩu admin mặc định của Jenkins:

```bash
kubectl exec --namespace cicd -it svc/jenkins -c jenkins -- /bin/cat /run/secrets/additional/chart-admin-password
```

### 3. Cấu hình Credentials trên Jenkins

Trong **Manage Jenkins → Credentials**, tạo các credentials sau:
1. `dockerhub-creds` (*Username with password*): Tài khoản + Access Token Docker Hub.
2. `rke2-kubeconfig` (*Secret file*): File kubeconfig của cụm RKE2 để deploy vào namespace `odoo`.
3. `sonarqube-token` (*Secret text*): Token tạo từ SonarQube UI (`My Account → Security → Generate Tokens`).
