# Bài làm DevOps – ShopLite

Họ tên: Nguyễn Việt Nam
Mã sinh viên: PTIT-HN-101
Lớp: K24-CNTT4
Repository: https://github.com/Breaveluv/HN-K24-CNTT4-DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Chạy `docker compose -f junior/docker-compose.yml up -d --build` báo lỗi không tìm thấy context build `./app` ngay trên terminal. | Trong `junior/docker-compose.yml`, đường dẫn tương đối tính từ thư mục `junior/`, nên `build: ./app` tìm `junior/app` (không tồn tại). | Sửa `build: ./app` thành `build: ../app` trong `junior/docker-compose.yml`. | `docker compose -f junior/docker-compose.yml config` và `docker compose -f junior/docker-compose.yml up -d --build` |
| 2 | `api` không kết nối được PostgreSQL (`UnknownHostException: postgres` xem bằng `docker compose -f junior/docker-compose.yml logs api`). | `postgres` chỉ nằm trong network `data`, còn `api` chỉ nằm trong network `backend` nên hai container không giao tiếp được với nhau. | Cho dịch vụ `api` tham gia cả hai network `data` và `backend` (giữ `gateway` chỉ ở `backend`, `postgres` chỉ ở `data`). | `docker compose -f junior/docker-compose.yml logs api` và `curl -s http://localhost:8090/actuator/health` |
| 3 | `api` báo lỗi `Connection refused` khi kết nối tới `postgres:5433` (xem trong `docker compose -f junior/docker-compose.yml logs api`). | Biến môi trường `DB_PORT` cấu hình sai thành `"5433"`, trong khi PostgreSQL bên trong container mặc định lắng nghe ở cổng `5432`. | Đổi `DB_PORT: "5433"` thành `DB_PORT: "5432"`. | `curl -s http://localhost:8090/actuator/health` trả `"database":"PostgreSQL"` và `"status":"UP"` |
| 4 | Gọi `curl http://localhost:8090/api/products` báo lỗi kết nối (`Empty reply from server` / `Connection reset`), trong khi container `gateway` vẫn đang chạy. | Trong `junior/nginx/default.conf`, Nginx lắng nghe cổng `80` (`listen 80;`), nhưng `junior/docker-compose.yml` ánh xạ cổng sai thành `"8090:8080"`. | Đổi `ports` của dịch vụ `gateway` từ `"8090:8080"` sang `"8090:80"` (và không mở cổng cho `postgres`, `api`). | `curl -i http://localhost:8090/api/products` trả HTTP 200 |
| 5 | Khởi động lần đầu trên volume trống (`down -v` rồi `up -d`), `api` kết nối DB khi `postgres` chưa sẵn sàng nên lỗi/khởi động lại; `docker compose ps` không hiện trạng thái `(healthy)`. | Thiếu `healthcheck` cho `postgres` và `api`, và `depends_on` của `api` chỉ chờ container khởi chạy chứ chưa chờ `condition: service_healthy`. | Thêm `healthcheck` bằng `pg_isready` cho `postgres`, `wget` kiểm tra `/actuator/health` cho `api`; đặt `depends_on` với `condition: service_healthy` cho `api` (chờ `postgres`) và `gateway` (chờ `api`); thêm `restart: unless-stopped` cho cả 3 dịch vụ và giới hạn bộ nhớ `512M` cho `api`. | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build --wait`, sau đó kiểm tra `docker compose -f junior/docker-compose.yml ps` và `docker inspect --format '{{.RestartCount}} {{.State.Health.Status}} {{.HostConfig.Memory}}' shoplite-csv-api-1` (trả `0 healthy 536870912`) |
| 6 | Khi chạy trong Docker Compose, `api` dùng H2 trong bộ nhớ thay vì PostgreSQL (thấy `"database":"H2"` ở `/actuator/health` hoặc dữ liệu mất sau khi `down` rồi `up`). | `app/Dockerfile` trước đó gán cứng `ENV SPRING_PROFILES_ACTIVE=local`, làm kích hoạt profile H2 ngay cả khi chạy với PostgreSQL. | Xoá `ENV SPRING_PROFILES_ACTIVE=local` khỏi `app/Dockerfile` (khi chạy độc lập chỉ truyền qua `-e SPRING_PROFILES_ACTIVE=local`), đồng thời thêm `ARG APP_VERSION=dev` và `ENV APP_VERSION=${APP_VERSION}`. | `curl -s http://localhost:8090/actuator/health` xác nhận `"database":"PostgreSQL"`; chạy độc lập `docker run -e SPRING_PROFILES_ACTIVE=local -p 8080:8080 ...` vẫn trả `UP` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai tên runner (`ubuntu-lastest`)**:
   - *Hiện tượng*: Job không chạy được / báo lỗi runner không hợp lệ trên tab GitHub Actions.
   - *Nguyên nhân*: Gõ sai chính tả `ubuntu-lastest` thay vì `ubuntu-latest`.
   - *Cách sửa*: Đổi `runs-on: ubuntu-latest`.
2. **Thiếu `permissions` để đẩy image lên GHCR**:
   - *Hiện tượng*: Bước push image thất bại với lỗi quyền (`permission_denied: write_package` / `403 Forbidden`) trong log GitHub Actions.
   - *Nguyên nhân*: Workflow không khai báo quyền `packages: write` cho `GITHUB_TOKEN`.
   - *Cách sửa*: Thêm khối `permissions: contents: read` và `packages: write`.
3. **Bước `Test` chạy sai thư mục làm việc**:
   - *Hiện tượng*: Lỗi `./gradlew: No such file or directory` trong log bước `Test`.
   - *Nguyên nhân*: `gradlew` nằm trong thư mục `app/`, không phải thư mục gốc repository.
   - *Cách sửa*: Tách riêng job `test` với `chmod +x app/gradlew`, `working-directory: app`, cache Gradle bằng `gradle/actions/setup-gradle@v4`, chạy `./gradlew test --no-daemon`, và cho job `build-and-push` khai báo `needs: test` (đảm bảo chỉ đẩy image khi test xanh).
4. **Sai địa chỉ registry khi đăng nhập GHCR (`ghcr.com`)**:
   - *Hiện tượng*: Bước `Login GHCR` hoặc `Build and push` thất bại do đăng nhập sai registry.
   - *Nguyên nhân*: Cấu hình `registry: ghcr.com` thay vì `ghcr.io`.
   - *Cách sửa*: Sửa thành `registry: ghcr.io`.
5. **Sai đường dẫn Dockerfile (`file: Dockerfile`)**:
   - *Hiện tượng*: Bước `Build and push` lỗi `Dockerfile: no such file or directory`.
   - *Nguyên nhân*: `docker/build-push-action@v6` tính đường dẫn `file` từ thư mục gốc repo, không phải từ `context`.
   - *Cách sửa*: Đổi thành `file: ./app/Dockerfile`.
6. **Tên chủ repository chứa chữ hoa trong tag image (`Breaveluv`)**:
   - *Hiện tượng*: `docker/build-push-action@v6` báo lỗi `invalid tag` / `repository name must be lowercase`.
   - *Nguyên nhân*: `github.repository_owner` có chữ hoa (`Breaveluv`), nhưng tên image OCI/GHCR bắt buộc viết thường hoàn toàn.
   - *Cách sửa*: Chuyển `github.repository_owner` sang chữ thường bằng `tr '[:upper:]' '[:lower:]'`, đẩy cả 2 tag `ghcr.io/breaveluv/shoplite-api:<tag>` và `ghcr.io/breaveluv/shoplite-api:latest`, đồng thời truyền `build-args: APP_VERSION=${{ github.ref_name }}` để `GET /api/version` trả đúng tên tag phát hành.
   - *Kiểm chứng*: Đẩy tag `git tag -a deploy-1 -m "Release deploy-1" && git push origin deploy-1`, xem tab Actions xanh cả 2 job (`test` và `build-and-push`), đổi package sang Public, sau đó chạy `docker run -e SPRING_PROFILES_ACTIVE=local -p 8080:8080 ghcr.io/breaveluv/shoplite-api:deploy-1` và kiểm tra `curl http://localhost:8080/api/version` trả `{"version":"deploy-1"}`.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Kiểm tra mục 4.2.3 và chẩn đoán toàn bộ lỗi khiến `junior/docker-compose.yml` không khởi chạy được, bổ sung healthcheck và các tiêu chí nâng cao 4.3.4 (a, b). | Liệt kê 5 lỗi trong `junior/docker-compose.yml` (`build: ./app`, thiếu network `data` ở `api`, `DB_PORT: 5433`, `gateway` map `8090:8080`, thiếu `healthcheck` và `condition: service_healthy`) cùng phát hiện `ENV SPRING_PROFILES_ACTIVE=local` bị gán cứng trong `app/Dockerfile`; đề xuất thêm `restart: unless-stopped` và `deploy.resources.limits.memory: 512M`. | **Giữ** toàn bộ phần sửa lỗi cấu hình, healthcheck và bỏ `ENV SPRING_PROFILES_ACTIVE=local` vì đã tự kiểm chứng thực tế bằng `docker compose -f junior/docker-compose.yml up -d --build --wait`, kiểm tra `RestartCount=0`, trạng thái `healthy`, `Memory=536870912` và `database: PostgreSQL`. **Sửa** bước build trong `app/Dockerfile` từ `./gradlew` sang `gradle bootJar --no-daemon` (dùng Gradle có sẵn trong image `gradle:8.7-jdk17`) để tránh lỗi ký tự CRLF khi build trên Windows và tránh tải lại wrapper chậm. |
| 2 | Rà soát và sửa các lỗi trong `.github/workflows/release.yml` theo mục 4.3.2 và bổ sung yêu cầu nâng cao 4.3.4 (c, d). | Chỉ ra 6 lỗi (`ubuntu-lastest`, thiếu `permissions: packages: write`, thiếu `working-directory: app`, sai `ghcr.com`, sai `file: Dockerfile`, chưa lowercase `github.repository_owner`); đề xuất tách 2 job `test` và `build-and-push` (`needs: test`), đẩy kèm tag `latest` và truyền `build-args: APP_VERSION=${{ github.ref_name }}`. | **Giữ** cấu trúc 2 job với `needs: test`, chuyển chữ thường owner và `build-args: APP_VERSION` vì đáp ứng rõ cả 4.3.2 và 4.3.4 (c, d). **Bổ sung** `provenance: false` để manifest trên GitHub Packages gọn sạch, sau đó tự kiểm chứng build standalone với `--build-arg APP_VERSION=deploy-1` và theo dõi workflow xanh trên GitHub Actions sau khi push tag `deploy-1`. |
