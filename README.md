# Ansible Monitoring

Project cài đặt node_exporter, Prometheus và Grafana trên Ubuntu/Debian.
Máy nào cài thành phần nào được quyết định hoàn toàn bằng group trong
`inventory/hosts.ini`.

## Khai báo máy

- `node_exporters`: tất cả Linux VM cần thu thập CPU, RAM, disk và network.
- `prometheus`: máy cài Prometheus.
- `grafana`: máy cài Grafana.

Một máy có thể nằm trong nhiều group. Ví dụ `monitoring-01` nằm trong cả
`prometheus` và `grafana` để cài chung hai dịch vụ.

Prometheus tự tạo target từ toàn bộ host trong group `node_exporters`. Nếu SSH
dùng IP quản trị nhưng Prometheus phải scrape qua IP khác, khai báo riêng:

```ini
vm-01 ansible_host=10.10.10.11 node_exporter_address=172.16.10.11
```

Playbook sẽ tự ưu tiên `node_exporter_address` làm địa chỉ scrape trong mô hình
hai mạng; nếu không khai báo thì dùng `ansible_host`.

## Chạy

```bash
cd /home/nguyennk/ansible-monitoring
ansible all -m ping -u nguyennk
ansible-playbook site.yml -u nguyennk --check --diff
ansible-playbook site.yml -u nguyennk
```

Nếu user SSH cần nhập mật khẩu sudo:

```bash
ansible-playbook site.yml -u nguyennk --ask-become-pass
```

Chỉ cài một thành phần:

```bash
ansible-playbook site.yml -u nguyennk --limit node_exporters
ansible-playbook site.yml -u nguyennk --limit prometheus
ansible-playbook site.yml -u nguyennk --limit grafana
```

## Chạy theo tag

Mỗi role mang tag tương ứng và tag này được truyền xuống toàn bộ task trong role:

```bash
ansible-playbook site.yml -u nguyennk --list-tags
ansible-playbook site.yml -u nguyennk --tags node_exporter
ansible-playbook site.yml -u nguyennk --tags prometheus
ansible-playbook site.yml -u nguyennk --tags prometheus_config
ansible-playbook site.yml -u nguyennk --tags grafana
```

Khi thêm một VM mới, chỉ cài node_exporter trên VM đó rồi cập nhật danh sách target trên Prometheus:

```bash
ansible-playbook site.yml -u nguyennk --limit TEN_VM_MOI -t node_exporter
ansible-playbook site.yml -u nguyennk --limit prometheus -t prometheus_config
```

Có thể kết hợp với giới hạn host group:

```bash
ansible-playbook site.yml -u nguyennk --limit node_exporters --tags node_exporter
ansible-playbook site.yml -u nguyennk --limit prometheus --tags prometheus
ansible-playbook site.yml -u nguyennk --limit grafana --tags grafana
```

## Truy cập và kiểm tra

- node_exporter: `http://IP_VM:9100/metrics`
- Prometheus: `http://IP_MONITORING:9090/targets`
- Grafana: `http://IP_MONITORING:3000`
- Grafana đăng nhập lần đầu mặc định là `admin` / `admin`; đổi mật khẩu ngay.

Không mở cổng thẳng ra Internet. Chỉ cho phép monitoring server tới TCP 9100,
và chỉ mạng quản trị tới TCP 9090/3000.

