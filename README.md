# odoo-devsecops-platform

## Repository Structure

```text
.
├── ansible/                              # Cài đặt và cấu hình hạ tầng cụm
│   ├── ansible.cfg
│   ├── inventory/
│   │   ├── hosts.ini
│   │   └── group_vars/
│   │       └── all.yml
│   └── playbooks/
│       ├── 01-setup-squid-proxy.yml      # Squid Proxy
│       ├── 02-install-rke2.yml           # RKE2 và Cilium
│       └── 03-install-longhorn.yml       # Longhorn Persistent Storage
├── k8s-resources/                        # Tài nguyên triển khai trên Kubernetes
│   ├── monitoring/
│   │   └── kube-prometheus-stack/
│   │       ├── values.yaml
│   │       └── secrets.example.yaml
│   ├── odoo/                             # Định hướng mở rộng
│   └── argocd/                           # Định hướng mở rộng
└── README.md
```

- `ansible/` quản lý cài đặt hạ tầng và các dịch vụ nền của cụm: Squid Proxy, RKE2/Cilium và Longhorn.
- `k8s-resources/` chứa cấu hình/tài nguyên triển khai trên Kubernetes, hiện có `k8s-resources/monitoring/kube-prometheus-stack/`; có thể mở rộng thêm `odoo/` và `argocd/`.

## Lưu ý cấu hình `hosts.ini`, Bảo mật & Mở rộng quy mô (Scaling)

Cập nhật `ansible/inventory/hosts.ini` theo mẫu sau. Thay các placeholder IP bằng địa chỉ hiện tại của EC2:

```ini
[controller]
rke2-controller ansible_host=<CONTROLLER_PUBLIC_IP> private_ip=<CONTROLLER_PRIVATE_IP>

[workers]
rke2-worker1 ansible_host=<WORKER_1_PRIVATE_IP>
rke2-worker2 ansible_host=<WORKER_2_PRIVATE_IP>

[workers:vars]
ansible_ssh_common_args='-o ProxyCommand="ssh -i ~/.ssh/keypair-rke2-cluster.pem -W %h:%p ubuntu@{{ controller_public_ip }}"'
```

### Bảo mật truy cập và Secrets

- Nếu không dùng Elastic IP, cập nhật `<CONTROLLER_PUBLIC_IP>` khi EC2 khởi động lại và public IP thay đổi.
- Giới hạn quyền private key bằng `chmod 400 ~/.ssh/keypair-rke2-cluster.pem`; tuyệt đối không commit private key lên GitHub.
- Sao chép `secrets.example.yaml` thành `secrets.yaml` riêng rồi điền mật khẩu/token thật. `.gitignore` chặn file Secret thật và giữ lại các file `*.example.yaml`/`*.example.yml` làm mẫu. Không đưa secret thật vào file mẫu. Lưu ý `.gitignore` không tự bỏ theo dõi file đã được Git track trước đó; hãy kiểm tra các Secret từng được thêm vào repository trước khi push.

### Mở rộng quy mô

1. **Scale Worker (số lượng Worker Nodes):** Thêm hoặc xóa các dòng node trong nhóm `[workers]` của `hosts.ini`. Khi chạy lại các playbook tương ứng, node được khai báo đúng group và đáp ứng điều kiện mạng sẽ nhận cấu hình Squid Proxy, RKE2 Agent và phần chuẩn bị Longhorn; không cần sửa playbook hay `all.yml`. Longhorn sẽ quản lý các node đủ điều kiện trong cụm theo cấu hình của nó.
2. **Scale Controller (High Availability - HA):** Kiến trúc hiện tại hướng tới cụm đơn gồm `1 Controller`; controller mặc định có taint `NoSchedule`, nên workload thông thường được xếp lịch trên worker. Để chuyển sang HA với `3+ Controllers`, cần thiết kế Load Balancer (AWS NLB) phía trước các cổng `6443` và `9345`, đồng thời tách rõ logic khởi tạo controller đầu tiên (`controller_init`) khỏi logic để các controller tiếp theo tham gia cụm (`controller_join`). Đây là thay đổi kiến trúc, không chỉ là thêm host vào inventory hiện tại.
3. **Scale Cluster (nhiều cụm độc lập):** Tạo inventory riêng cho từng môi trường, ví dụ `ansible/inventory-dev/` và `ansible/inventory-prod/`, mỗi inventory chứa hosts và group vars tương ứng. Chạy playbook dùng chung với inventory được chọn qua `-i`, ví dụ từ thư mục `ansible/`:

   ```bash
   ansible-playbook -i inventory-dev/hosts.ini playbooks/02-install-rke2.yml
   ansible-playbook -i inventory-prod/hosts.ini playbooks/02-install-rke2.yml
   ```

   Cách này giữ nguyên mã nguồn trong `playbooks/` và tách dữ liệu cấu hình giữa các cụm.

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

Các lệnh sau chạy từ thư mục gốc của repository. Tạo Secret Grafana từ mẫu `k8s-resources/monitoring/kube-prometheus-stack/secrets.example.yaml` sau khi thay giá trị mật khẩu mẫu. Sau đó triển khai chart phiên bản `96.2.2`:

```bash
kubectl create namespace monitoring
kubectl apply -f k8s-resources/monitoring/kube-prometheus-stack/secrets.example.yaml
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --version 96.2.2 \
  -f k8s-resources/monitoring/kube-prometheus-stack/values.yaml
```

Values cơ bản cấu hình PVC của Prometheus, Alertmanager và Grafana sử dụng StorageClass `longhorn`; Grafana đọc thông tin admin từ Secret `grafana-admin-secret`. Phạm vi này chưa cấu hình Ingress, TLS hoặc Alertmanager receiver.

## Chặng 4: Cài đặt Jenkins & SonarQube (Docker + DevSecOps tools) bằng Ansible

Thư mục `jenkins/` chứa `Dockerfile` (Jenkins LTS JDK21 kèm Docker CLI, AWS CLI v2, `kubectl`, Helm, Trivy, Gitleaks, `sonar-scanner`, Checkov) và `docker-compose.yml` (Jenkins + SonarQube Community Build + PostgreSQL 15). Playbook `ansible/playbooks/04-setup-jenkins.yml` cấu hình `vm.max_map_count=524288`, cài Docker Engine + Compose plugin trên EC2 Jenkins rồi build và khởi chạy stack ở cổng `8080` (Jenkins) và `9000` (SonarQube).

### Điều kiện trước khi chạy

- Đã `terraform apply` từ repo `odoo-devsecops-infra` để tạo EC2 Jenkins (Public Subnet) với key pair `keypair-ci-cd-instance` và mở TCP `22`, `8080`, `9000` trên `jenkins-sg`.
- Đảm bảo private key tồn tại tại `~/.ssh/keypair-ci-cd-instance.pem` (`chmod 400`).
- Bỏ comment và cập nhật `jenkins_public_ip` trong nhóm `[jenkins]` của file `ansible/inventory/hosts.ini`.

### Cài đặt và xác minh

Chạy từ thư mục `ansible/`:

```bash
ansible jenkins -m ping
ansible-playbook playbooks/04-setup-jenkins.yml
```

Sau khi playbook hoàn tất:
- Truy cập Jenkins Web UI tại `http://<JENKINS_PUBLIC_IP>:8080`.
- Truy cập SonarQube Web UI tại `http://<JENKINS_PUBLIC_IP>:9000` (tài khoản mặc định `admin` / `admin`; từ trong Jenkins pipeline gọi nội bộ qua `http://sonarqube:9000`).
- Lấy mật khẩu khởi tạo ban đầu của Jenkins:

```bash
ssh -i ~/.ssh/keypair-ci-cd-instance.pem ubuntu@<JENKINS_PUBLIC_IP> "sudo docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword"
```
