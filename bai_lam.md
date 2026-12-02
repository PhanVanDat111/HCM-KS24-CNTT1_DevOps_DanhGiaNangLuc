# Bài làm DevOps – ShopLite

Họ tên:
Mã sinh viên:
Lớp:
Repository: https://github.com/PhanVanDat111/HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Container `db` thoát ngay khi khởi động (`Error: Database is uninitialized and superuser password is not specified` trong `docker compose logs db`) | `junior/docker-compose.yml` dùng `${POSTGRES_PASSWORD}` nhưng `junior/.env` chỉ khai báo `DB_PASSWORD` | Đổi `POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}` thành `POSTGRES_PASSWORD: ${DB_PASSWORD}` | `docker compose -f junior/docker-compose.yml ps` (`db` ở trạng thái `healthy`) |
| 2 | Container `app` lỗi kết nối DB (`UnknownHostException: postgres` trong `docker compose logs app`) | `junior/docker-compose.yml` đặt `DB_HOST: postgres` nhưng tên dịch vụ CSDL là `db` | Đổi `DB_HOST: postgres` thành `DB_HOST: db` | `curl http://localhost:8080/actuator/health` trả `db` là `UP` |
| 3 | `app` khởi động trước khi PostgreSQL sẵn sàng trên volume trống và bị lỗi kết nối lần đầu | `depends_on: - db` chỉ chờ container chạy chứ chưa kiểm tra DB sẵn sàng | Thêm `healthcheck` (`pg_isready`) cho `db`, thêm `healthcheck` (`/actuator/health`) cho `app`, và đặt `depends_on: db: condition: service_healthy` | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build` không lỗi khởi động lại |
| 4 | Container `proxy` crash ngay (`nginx: [emerg] "server" directive is not allowed here in /etc/nginx/nginx.conf:1` trong `docker compose logs proxy`) | Mount file cấu hình vhost `default.conf` (chỉ có block `server {}`) đè lên `/etc/nginx/nginx.conf` | Đổi đường dẫn mount trong container thành `/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml ps` (`proxy` ở trạng thái `Up`) |
| 5 | `proxy` báo `host not found in upstream "shop-app:8080"` hoặc trả `502 Bad Gateway` | `junior/nginx/default.conf` cấu hình `proxy_pass http://shop-app:8080;` sai tên dịch vụ `app` | Sửa thành `proxy_pass http://app:8080;` và thêm `depends_on: app: condition: service_healthy` cho `proxy` | `curl http://localhost:8080/api/products` trả HTTP 200 |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Trigger sai loại ref:** `on.push.branches: ['release-*']` không chạy khi push tag; sửa thành `on.push.tags: ['release-*']`.
2. **Thiếu quyền đẩy image lên GHCR:** Thêm `permissions: contents: read, packages: write` để `GITHUB_TOKEN` có quyền push package lên `ghcr.io`.
3. **Sai phiên bản JDK:** `java-version: '11'` không chạy được dự án yêu cầu Java 17; sửa thành `java-version: '17'`.
4. **Sai thư mục chạy test:** `./gradlew test` chạy ở root sẽ báo không tìm thấy file; thêm `working-directory: app` và `chmod +x gradlew && ./gradlew test --no-daemon`.
5. **Sai Docker build context:** `context: .` không có `Dockerfile`; sửa thành `context: ./app`.
6. **Tên image GHCR chứa chữ hoa:** `github.repository_owner` (`PhanVanDat111`) có chữ hoa gây lỗi định dạng tên image Docker; chuyển về chữ thường bằng `tr '[:upper:]' '[:lower:]'` trước khi gắn tag.
7. **Nâng cao (4.3.4):** Tách job `test` và `image` (`needs: test`) để chỉ push khi test xanh; gắn thêm tag `latest`; truyền `build-args: APP_VERSION=${{ github.ref_name }}` kết hợp `ARG APP_VERSION` / `ENV APP_VERSION` trong `app/Dockerfile` để `/api/version` trả đúng tên tag phát hành.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Phân tích nguyên nhân `junior/docker-compose.yml` và `nginx/default.conf` không chạy được cùng nhau | Chỉ ra các lỗi: lệch biến `POSTGRES_PASSWORD`/`DB_PASSWORD`, sai `DB_HOST`, mount đè `/etc/nginx/nginx.conf`, sai upstream `shop-app` và thiếu `healthcheck` | **Giữ** toàn bộ phần sửa lỗi cấu hình; **sửa** `healthcheck` của `app` dùng `wget` sẵn có trong `eclipse-temurin:17-jre-alpine` thay vì `curl` (vì image Alpine JRE không cài sẵn `curl`) |
| 2 | Kiểm tra lỗi trong `.github/workflows/release.yml` khi push tag `release-*` lên GHCR | Sửa trigger sang `tags`, nâng JDK lên 17, thêm `working-directory: app`, đổi `context: ./app`, thêm `permissions: packages: write`, chuẩn hóa lowercase cho owner | **Giữ** các bản sửa và **bổ sung** tách job `test` -> `image` (`needs: test`), gắn thêm tag `latest` và truyền `APP_VERSION` qua `build-args` |
