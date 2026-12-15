# odoo-devsecops-platform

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

## Chặng 3: Cài đặt Jenkins & SonarQube (Docker + DevSecOps tools) bằng Ansible

Thư mục `jenkins/` chứa `Dockerfile` (Jenkins LTS JDK21 kèm Docker CLI, AWS CLI v2, `kubectl`, Helm, Trivy, Gitleaks, `sonar-scanner`, Checkov) và `docker-compose.yml` (Jenkins + SonarQube Community Build + PostgreSQL 15). Playbook `ansible/playbooks/03-setup-jenkins.yml` cấu hình `vm.max_map_count=524288`, cài Docker Engine + Compose plugin trên EC2 Jenkins rồi build và khởi chạy stack ở cổng `8080` (Jenkins) và `9000` (SonarQube).

### Điều kiện trước khi chạy

- Đã `terraform apply` từ repo `odoo-devsecops-infra` để tạo EC2 Jenkins (Public Subnet) với key pair `keypair-ci-cd-instance` và mở TCP `22`, `8080`, `9000` trên `jenkins-sg`.
- Đảm bảo private key tồn tại tại `~/.ssh/keypair-ci-cd-instance.pem` (`chmod 400`).
- Bỏ comment và cập nhật `jenkins_public_ip` trong nhóm `[jenkins]` của file `ansible/inventory/hosts.ini`.

### Cài đặt và xác minh

Chạy từ thư mục `ansible/`:

```bash
ansible jenkins -m ping
ansible-playbook playbooks/03-setup-jenkins.yml
```

Sau khi playbook hoàn tất:
- Truy cập Jenkins Web UI tại `http://<JENKINS_PUBLIC_IP>:8080`.
- Truy cập SonarQube Web UI tại `http://<JENKINS_PUBLIC_IP>:9000` (tài khoản mặc định `admin` / `admin`; từ trong Jenkins pipeline gọi nội bộ qua `http://sonarqube:9000`).
- Lấy mật khẩu khởi tạo ban đầu của Jenkins:

```bash
ssh -i ~/.ssh/keypair-ci-cd-instance.pem ubuntu@<JENKINS_PUBLIC_IP> "sudo docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword"
```
