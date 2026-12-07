# MD05_SS15_Ex04 — Tự động hóa Giám sát với `file_sd_configs` (Service Discovery)

## 1. Mục tiêu
Thay thế `static_configs` cứng nhắc bằng cơ chế **File-based Service Discovery (`file_sd_configs`)**. Khi hệ thống Microservices scale up/down thêm bớt node mới, Sysadmin hoặc script CI/CD chỉ cần cập nhật file `targets.json` — Prometheus sẽ tự động nạp lại danh sách target mà **không cần `reload` hay `restart`**.

## 2. File cấu hình
- [`prometheus.yml`](./prometheus.yml):
  ```yaml
  global:
    scrape_interval: 15s

  scrape_configs:
    - job_name: 'microservices'
      file_sd_configs:
        - files:
            - '/etc/prometheus/targets.json'
          refresh_interval: 15s
  ```
- [`targets.json`](./targets.json):
  ```json
  [
    {
      "targets": [
        "10.0.0.51:8080",
        "10.0.0.52:8080"
      ],
      "labels": {
        "env": "production"
      }
    }
  ]
  ```

## 3. Cách vận hành khi thêm/xóa Server
1. Mount cả `prometheus.yml` và `targets.json` vào `/etc/prometheus/` trong container Prometheus:
   ```bash
   docker run -d --name prometheus -p 9090:9090 \
     -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml:ro \
     -v $(pwd)/targets.json:/etc/prometheus/targets.json:ro \
     prom/prometheus:latest
   ```
2. Khi mở rộng thêm `10.0.0.53:8080`, chỉ cần sửa `targets.json` trên Host; Prometheus sẽ tự đọc lại sau mỗi `refresh_interval` (`15s`) và hiển thị target mới kèm nhãn `env="production"` trên `/targets` mà **không cần gọi `/-/reload` hay restart**.

## 4. Kiểm chứng cấu hình
- `targets.json`: JSON hợp lệ.
- `promtool check config`: `SUCCESS: /etc/prometheus/prometheus.yml is valid prometheus config file syntax`.
