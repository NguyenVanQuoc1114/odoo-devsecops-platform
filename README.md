# odoo-devsecops-platform

## Repository Structure

```text
.
├── .gitignore
├── ansible/                              # Cài đặt và cấu hình hạ tầng cụm
│   ├── ansible.cfg
│   ├── inventory/
│   │   ├── group_vars/
│   │   │   └── all.yml
│   │   └── hosts.ini.example             # Không đưa hosts.ini cục bộ vào sơ đồ/commit
│   ├── k8s-resources/charts/cert-manager/ # Chart source hiện có trong workspace
│   └── playbooks/
│       ├── 01-setup-squid-proxy.yml      # Squid Proxy
│       ├── 02-install-rke2.yml           # RKE2 và Cilium
│       └── 03-install-longhorn.yml       # Longhorn Persistent Storage
├── k8s-resources/                        # Tài nguyên triển khai trên Kubernetes
│   ├── argocd/
│   │   ├── platform-monitoring-application.yaml
│   │   └── values.yaml
│   ├── cert-manager/
│   │   └── cluster-issuer.yaml           # ClusterIssuer self-signed cho TLS nội bộ
│   ├── charts/                           # Chart tải về; được .gitignore bỏ qua
│   │   ├── argo-cd/                      # Nội dung chart cục bộ, không liệt kê từng file
│   │   └── kube-prometheus-stack/        # Nội dung chart cục bộ, không liệt kê từng file
│   └── monitoring/
│       ├── dashboards/
│       │   ├── json/
│       │   │   ├── custom-namespace-workload.json
│       │   │   ├── custom-podinfo-app.json
│       │   │   └── custom-nodes-resources.json
│       │   └── kustomization.yaml
│       ├── kube-prometheus-stack/
│       │   ├── secrets.example.yaml
│       │   └── values.yaml
│       ├── rules/
│       │   ├── custom-alerts.yaml
│       │   ├── node-memory-alerts.yaml
│       │   └── odoo-alerts.yaml
│       ├── sample-app/
│       │   └── podinfo.yaml
│       └── servicemonitors/
│           ├── cert-manager-servicemonitor.yaml
│           ├── longhorn-servicemonitor.yaml # Legacy comment-only file; no ServiceMonitor resource
│           └── podinfo-servicemonitor.yaml
├── local-scripts/
│   └── sync-ip.sh.example                 # Đồng bộ IP và làm mới chứng chỉ RKE2
└── README.md
```

- `ansible/` quản lý cài đặt hạ tầng và các dịch vụ nền của cụm: Squid Proxy, RKE2/Cilium và Longhorn. Inventory thật `ansible/inventory/hosts.ini` có trong workspace nhưng được `.gitignore` bỏ qua; sơ đồ chỉ liệt kê file mẫu. Workspace cũng đang có chart source tại `ansible/k8s-resources/charts/cert-manager/`; quy tắc `k8s-resources/charts/` trong `.gitignore` chỉ bỏ qua thư mục chart ở gốc, không bao phủ đường dẫn dưới `ansible/`, nên cần rà soát thư mục này trước khi commit.
- `k8s-resources/` chứa cấu hình/tài nguyên triển khai trên Kubernetes; `argocd/` lưu Helm values và GitOps Application chỉ dành cho Platform Add-ons (Monitoring). Ứng dụng Odoo được triển khai độc lập bởi Jenkins pipeline trong repository `odoo-app`, không do Argo CD của repository này quản lý. `k8s-resources/charts/` là chart tham khảo tải cục bộ và được `.gitignore` bỏ qua. Trong `monitoring/`, `dashboards/kustomization.yaml` dùng `configMapGenerator` để đóng gói các JSON thành ConfigMap cho Grafana sidecar; các thư mục còn lại lưu cấu hình chart, Podinfo, alert rules và ServiceMonitor. `longhorn-servicemonitor.yaml` hiện chỉ là file legacy có comment, không khai báo tài nguyên.
- `local-scripts/sync-ip.sh.example` là bản mẫu; script tùy chỉnh `sync-ip.sh` bị `.gitignore` bỏ qua. `.gitignore` không tự ngừng theo dõi các file đã được Git track trước đó, nên kiểm tra trạng thái các file nhạy cảm trước khi push.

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

Playbook cài đặt và khởi động Squid trên controller, cho phép mạng private được cấu hình cho cụm sử dụng proxy cổng `3128`, rồi cấu hình biến môi trường và APT proxy trên workers.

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

Playbook tải kubeconfig về `~/.kube/config`, thay endpoint localhost bằng public IP của controller và đặt quyền file `0600`. Cài `kubectl` trên WSL nếu chưa có, sau đó xác minh:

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

Các lệnh sau chạy từ thư mục gốc của repository. Không điền mật khẩu, token, webhook URL hay địa chỉ email thật vào `secrets.example.yaml` hoặc `values.yaml`. Grafana admin Secret được tạo trực tiếp từ terminal bằng mật khẩu nhập ẩn. Không bật shell tracing (`set -x`) khi nhập secret:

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

Cài chart phiên bản `96.2.2` từ Artifact Hub theo một trong hai cách. Trước lệnh Helm đầu tiên, nhập địa chỉ người gửi và người nhận vào biến môi trường của shell; không ghi các địa chỉ này vào file cấu hình hoặc README. Giữ các biến trong shell để dùng cho những lệnh `helm upgrade` tiếp theo:

```bash
read -r -p "SMTP sender address: " SMTP_FROM
read -r -p "SMTP recipient address: " SMTP_TO
```

Các cờ `--set-string` dưới đây truyền địa chỉ SMTP vào cấu hình Helm khi cài đặt hoặc nâng cấp; mật khẩu ứng dụng SMTP vẫn lấy từ Kubernetes Secret.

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
  -f k8s-resources/monitoring/kube-prometheus-stack/values.yaml \
  --set-string "alertmanager.config.global.smtp_from=$SMTP_FROM" \
  --set-string "alertmanager.config.global.smtp_auth_username=$SMTP_FROM" \
  --set-string "alertmanager.config.receivers[1].email_configs[0].to=$SMTP_TO"
```

**Cách 2 — OCI Registry:** cài trực tiếp từ OCI Registry, không cần tải chart vào repository:

```bash
helm upgrade --install kube-prometheus-stack oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack \
  --namespace monitoring \
  --version 96.2.2 \
  -f k8s-resources/monitoring/kube-prometheus-stack/values.yaml \
  --set-string "alertmanager.config.global.smtp_from=$SMTP_FROM" \
  --set-string "alertmanager.config.global.smtp_auth_username=$SMTP_FROM" \
  --set-string "alertmanager.config.receivers[1].email_configs[0].to=$SMTP_TO"
```

Values cấu hình PVC của Prometheus, Alertmanager và Grafana sử dụng StorageClass `longhorn`; Grafana đọc thông tin admin từ Secret `grafana-admin-secret`. Trước lần cài Helm đầu tiên, tạo cả Secret Grafana ở trên và Secret `alertmanager-notifications-secret` theo hướng dẫn tại Câu 4; cấu hình Alertmanager khai báo Secret này để đọc webhook/password.

## Câu 2: Cài đặt `cert-manager` và cấu hình Cilium Ingress TLS

Phần này yêu cầu Cilium Ingress Controller đã được bật theo Chặng 2. Các Ingress dùng `ingressClassName: cilium`; `cert-manager` tạo chứng chỉ self-signed cho các hostname nội bộ trong miền `.monitoring.local`.

Thêm Helm repository Jetstack (chart `cert-manager` được phát hành trên Artifact Hub), cập nhật metadata và cài đặt `cert-manager` cùng CRDs:

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm upgrade --install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true
```

Sau khi cài chart, áp dụng ServiceMonitor để Prometheus scrape metrics của cert-manager:

```bash
kubectl apply -f k8s-resources/monitoring/servicemonitors/cert-manager-servicemonitor.yaml
```

Tạo `ClusterIssuer` self-signed:

```bash
kubectl apply -f k8s-resources/cert-manager/cluster-issuer.yaml
```

Nâng cấp `kube-prometheus-stack` bằng `values.yaml` đã cấu hình Ingress/TLS cho cả ba giao diện (ví dụ dùng OCI Registry, cùng phiên bản chart `96.2.2`):

```bash
helm upgrade --install kube-prometheus-stack oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack \
  --namespace monitoring \
  --version 96.2.2 \
  -f k8s-resources/monitoring/kube-prometheus-stack/values.yaml \
  --set-string "alertmanager.config.global.smtp_from=$SMTP_FROM" \
  --set-string "alertmanager.config.global.smtp_auth_username=$SMTP_FROM" \
  --set-string "alertmanager.config.receivers[1].email_configs[0].to=$SMTP_TO"
```

Trên máy khách dùng để truy cập, thêm ánh xạ vào file `hosts` (thay `<CONTROLLER_PUBLIC_IP>` bằng Public IP hiện tại của Controller):

```text
<CONTROLLER_PUBLIC_IP> grafana.monitoring.local prometheus.monitoring.local alertmanager.monitoring.local
```

File thường nằm ở `/etc/hosts` trên Linux/macOS hoặc `C:\Windows\System32\drivers\etc\hosts` trên Windows. Sau đó truy cập `https://grafana.monitoring.local`, `https://prometheus.monitoring.local` và `https://alertmanager.monitoring.local`. Đảm bảo máy khách có thể kết nối HTTPS (TCP `443`) tới điểm vào Cilium. Vì issuer là self-signed, trình duyệt sẽ cảnh báo chứng chỉ không được CA công khai tin cậy; đây là hành vi dự kiến cho lab nội bộ.

## Câu 3: Triển khai Podinfo và cấu hình `ServiceMonitor`

Podinfo là ứng dụng mẫu siêu nhẹ có sẵn endpoint `/metrics`. Manifest tạo namespace `sample-app`, một replica của Deployment `podinfo` và Service `podinfo` với port có tên `http-metrics`. Từ thư mục gốc repository, áp dụng cả ứng dụng lẫn ServiceMonitor:

```bash
kubectl apply -f k8s-resources/monitoring/sample-app/podinfo.yaml
kubectl apply -f k8s-resources/monitoring/servicemonitors/podinfo-servicemonitor.yaml
```

Mở giao diện Prometheus, vào **Status → Targets** và xác nhận target `podinfo-servicemonitor` chuyển sang trạng thái **UP**. Nếu target chưa xuất hiện hoặc chưa `UP`, kiểm tra pod/service trong namespace `sample-app`, tên port `http-metrics` và label selector của ServiceMonitor.

## Câu 4: Prometheus Alert Rules và thông báo Slack/Email

### Tạo Secret cho Alertmanager

Tạo Secret `alertmanager-notifications-secret` trong namespace `monitoring`, với key `slack-api-url` cho Slack Incoming Webhook URL và key `smtp-password` cho SMTP/Gmail App Password. Alertmanager đọc chúng qua `slack_api_url_file` và `smtp_auth_password_file` trong `values.yaml`; đường dẫn file tương ứng được mount từ các key của Secret. Không dùng mật khẩu Gmail thông thường. Nhập các giá trị bí mật ẩn tại terminal rồi tạo Secret trực tiếp, không lưu chúng vào file:

```bash
read -r -s -p "Slack Incoming Webhook URL: " SLACK_API_URL; printf '\n'
read -r -s -p "SMTP App Password: " SMTP_APP_PASSWORD; printf '\n'
{
  printf 'slack-api-url=%s\n' "$SLACK_API_URL"
  printf 'smtp-password=%s\n' "$SMTP_APP_PASSWORD"
} | kubectl create secret generic alertmanager-notifications-secret --namespace monitoring --from-env-file=/dev/stdin
unset SLACK_API_URL SMTP_APP_PASSWORD
```

`secrets.example.yaml` chỉ minh họa cấu trúc và tên key; không thay placeholder bằng thông tin thật, không apply mẫu Secret và không commit Secret đã tạo. Các địa chỉ email không nằm trong Secret hoặc `values.yaml`: cung cấp chúng cho Helm bằng `--set-string` như các lệnh bên dưới (sender cũng là SMTP username; receiver là địa chỉ nhận). Nếu chạy Câu 4 trong shell mới, nhập lại `SMTP_FROM` và `SMTP_TO` bằng hai lệnh `read` ở Chặng 3 trước khi chạy Helm. Không đưa giá trị thật vào README.

### Áp dụng rule và cập nhật Helm release

```bash
kubectl apply -f k8s-resources/monitoring/rules/
helm upgrade --install kube-prometheus-stack oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack \
  --namespace monitoring \
  --version 96.2.2 \
  -f k8s-resources/monitoring/kube-prometheus-stack/values.yaml \
  --set-string "alertmanager.config.global.smtp_from=$SMTP_FROM" \
  --set-string "alertmanager.config.global.smtp_auth_username=$SMTP_FROM" \
  --set-string "alertmanager.config.receivers[1].email_configs[0].to=$SMTP_TO"
```

Lệnh áp dụng thư mục `rules/` tạo cả ba tài nguyên `PrometheusRule`: `custom-alerts.yaml` chứa `PodinfoAppDown`, `PodinfoHighLatency`, `CustomNodeCPUHigh`; `node-memory-alerts.yaml` chứa `CustomNodeMemoryHigh`, đánh giá RAM trên 80% riêng cho từng node; `odoo-alerts.yaml` chứa `OdooPodNotReady` (Pod trong namespace `odoo` không Ready ít nhất 30 giây) và `OdooPodCrashLooping` (hơn 2 lần restart trong 5 phút, duy trì 1 phút). Các rule gắn nhãn `notify: slack-email`; matcher của Alertmanager là `notify = "slack-email"` và chuyển alert phù hợp tới receiver `slack-and-email`, gửi đến kênh Slack được đặt trong `values.yaml` và địa chỉ email truyền qua Helm `--set-string`. Trong Prometheus UI, vào **Alerts** để theo dõi trạng thái rule; kiểm tra **Status → Targets** để chắc chắn các target liên quan đã được phát hiện.

### Kiểm thử `PodinfoAppDown`

Có thể scale ứng dụng về 0 để mô phỏng lỗi:

```bash
kubectl scale deployment podinfo -n sample-app --replicas=0
```

`PodinfoAppDown` dùng biểu thức `absent(up{job="podinfo", namespace="sample-app"}) == 1 or up{job="podinfo", namespace="sample-app"} == 0` và giữ điều kiện 30 giây. Vì vậy, khi scale về 0 và target biến mất khỏi service discovery, nhánh `absent(...)` vẫn có thể kích hoạt cảnh báo; nếu target còn được phát hiện nhưng scrape lỗi, nhánh `up == 0` sẽ bắt trường hợp đó. Sau khi kiểm thử scale ứng dụng trở lại:

```bash
kubectl scale deployment podinfo -n sample-app --replicas=1
```

## Câu 5: Tạo và nạp Custom Dashboards vào Grafana qua ConfigMap

Repo có ba dashboard Grafana tùy chỉnh độc lập với các dashboard có sẵn của Helm chart:

- `k8s-resources/monitoring/dashboards/json/custom-namespace-workload.json`: CPU/RAM theo Pod, tổng Pod và trạng thái Pod; biến `namespace` truy vấn động từ Prometheus, có lựa chọn `All`.
- `k8s-resources/monitoring/dashboards/json/custom-podinfo-app.json`: request rate, lỗi HTTP 5xx, latency P95 và số replica mong muốn/sẵn sàng của Podinfo.
- `k8s-resources/monitoring/dashboards/json/custom-nodes-resources.json`: RAM và CPU đã dùng/tổng, phần trăm sử dụng theo từng `instance` được Prometheus scrape (gồm Controller và các Worker có node-exporter).

`k8s-resources/monitoring/dashboards/kustomization.yaml` dùng `configMapGenerator` để tạo riêng từng ConfigMap từ các file trong `json/`, thêm label `grafana_dashboard: "1"` và tắt hậu tố hash để giữ tên cố định. Khi kube-prometheus-stack và sidecar dashboard đang hoạt động, áp dụng bằng Kustomize:

```bash
kubectl apply -k k8s-resources/monitoring/dashboards/
```

Sidecar theo dõi ConfigMap có label này và tự nạp/cập nhật dashboard; không cần `helm upgrade` chỉ để thêm dashboard. Khi mở rộng, thêm file `.json` vào `json/` rồi khai báo file đó cùng tên ConfigMap trong `configMapGenerator` của `kustomization.yaml`. Mở Grafana và vào **Dashboards** để tìm ba dashboard theo tiêu đề `Custom - ...`. Các truy vấn node dùng nhãn `instance` từ node-exporter thay vì cố định danh sách tên node.

## Argo CD và GitOps Applications

### Cài Argo CD

Các lệnh sau chạy từ thư mục gốc repository. `values.yaml` cấu hình Argo CD chạy đơn replica cho controller, server, repo-server và ApplicationSet, tắt `redis-ha`, bật chế độ HTTP cho server, và giữ Ingress tắt trong lúc thiết lập DNS. Cài chart Argo Helm phiên bản `10.20.12`:

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm upgrade --install argocd argo/argo-cd \
  --namespace argocd \
  --create-namespace \
  --version 10.20.12 \
  -f k8s-resources/argocd/values.yaml
```

Lấy mật khẩu admin ban đầu từ Secret của Argo CD (không đưa mật khẩu vào file hoặc Git):

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 --decode
printf '\n'
```

Để truy cập giao diện HTTP cục bộ bằng port-forward, chạy lệnh dưới đây rồi mở `http://localhost:8080`:

```bash
kubectl port-forward -n argocd svc/argocd-server 8080:80
```

`server.insecure: true` chỉ bật HTTP ở Argo CD server; không tự tạo Ingress hoặc mở cổng công khai. Giữ `server.ingress.enabled: false` cho tới khi cấu hình xong hostname/DNS Route 53 và Cilium Ingress; khi bật Ingress sau này, cần cấu hình TLS/đường truyền phù hợp.

### Áp dụng GitOps Applications

Argo CD trong repository này chỉ quản lý Platform Add-ons thông qua `platform-monitoring-application.yaml`; ứng dụng Odoo không thuộc phạm vi quản lý của Argo CD ở đây và được triển khai độc lập bởi Jenkins pipeline trong repository `odoo-app`.

`platform-monitoring-application.yaml` theo dõi nhánh `main` của repository platform và tự đồng bộ manifest YAML trong `k8s-resources/monitoring`, có `prune: true` và self-heal. Chart values/secrets mẫu cùng JSON dashboard được loại khỏi phạm vi Directory source. Application manifest trỏ tới URL `origin` của repository hiện tại.

**Quy trình an toàn bắt buộc:** luôn đẩy mã nguồn hoàn chỉnh cần triển khai lên nhánh chính (`main`) trước khi tạo Application bằng `kubectl apply -f k8s-resources/argocd/platform-monitoring-application.yaml`. Không áp dụng Application khi các thay đổi mong muốn chưa được push: vì `prune: true`, Argo CD có thể xem tài nguyên chưa có trong Git là không còn được khai báo và xóa nhầm chúng khỏi cluster.

```bash
git push origin main
kubectl apply -f k8s-resources/argocd/platform-monitoring-application.yaml
```

Nguồn Monitoring được khai báo kiểu `directory` (không phải Kustomize source), nên Argo CD không chạy `configMapGenerator` trong `dashboards/kustomization.yaml`. Tiếp tục áp dụng dashboard bằng `kubectl apply -k k8s-resources/monitoring/dashboards/` như mục Câu 5; có thể chuyển chúng sang một Application dùng Kustomize riêng trong bước GitOps tiếp theo.
