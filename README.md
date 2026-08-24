# Bài 1: Phân Tích & Lựa Chọn Giải Pháp Triển Khai Langfuse
> **Hệ thống:** RikkeiPay Assistant – LLMOps Infrastructure  
> **Vai trò:** AI Integration Engineer @ Rikkei Group

---

## 1. Tổng Quan 3 Phương Án

| Tiêu chí | **Phương án A** *(PostgreSQL only)* | **Phương án B** *(PostgreSQL + ClickHouse)* | **Phương án C** *(External PostgreSQL)* |
|---|---|---|---|
| **Mô tả** | Self-host tối giản, chỉ dùng PostgreSQL | Self-host đầy đủ, kết hợp ClickHouse | Docker kết nối PostgreSQL bên ngoài (AWS RDS...) |
| **Bảo mật** | Trung bình – DB trong Docker, dễ lộ nếu sai cấu hình | Trung bình – tương tự A, thêm ClickHouse cần bảo vệ | Cao – DB tách biệt, do đội DBA/cloud quản lý |
| **RAM/CPU** | Thấp (~1-2 GB RAM) | Cao (~4-8 GB RAM, ClickHouse tiêu thụ lớn) | Thấp – Docker chỉ chạy app, DB ở ngoài |
| **Storage** | Nhỏ gọn | Lớn – ClickHouse lưu nhiều analytics data | Linh hoạt – do cloud/server ngoài quản lý |
| **Độ phức tạp** | Đơn giản – ít service nhất | Cao – nhiều service, cấu hình phức tạp | Trung bình – cần cấu hình kết nối, tường lửa |
| **Analytics** | Giới hạn – PostgreSQL chậm với truy vấn lớn | Mạnh – ClickHouse tối ưu cho analytics traces | Phụ thuộc PostgreSQL (tốt hơn A nếu dùng RDS mạnh) |
| **Backup & Recovery** | Rủi ro – tự quản lý backup PostgreSQL trong Docker | Phức tạp – phải backup cả PostgreSQL lẫn ClickHouse | Tốt nhất – AWS RDS có auto-backup, point-in-time recovery |
| **Downtime** | Cao khi upgrade | Cao hơn A khi upgrade | Thấp – DB độc lập, chỉ restart app container |
| **Phù hợp với** | Dev / Test local | Staging / Analytics nặng | **Production / Banking** |

---

## 2. Phân Tích Chi Tiết

### Phương án A – PostgreSQL Only (Tối giản)

```yaml
# docker-compose.yml (mô phỏng)
services:
  langfuse:
    image: langfuse/langfuse:latest
    environment:
      DATABASE_URL: postgresql://postgres:password@db:5432/langfuse
  db:
    image: postgres:15
    volumes:
      - pgdata:/var/lib/postgresql/data
```

**Ưu điểm:**
- Khởi động nhanh, RAM thấp → phù hợp dev local
- Cấu hình đơn giản, ít service

**Nhược điểm:**
- Không có ClickHouse → analytics traces bị giới hạn, truy vấn chậm khi dữ liệu lớn
- Backup thủ công, dễ mất dữ liệu nếu volume Docker bị xóa
- **Không đạt yêu cầu bảo mật cho hệ thống ngân hàng**

---

### Phương án B – PostgreSQL + ClickHouse (Đầy đủ)

```yaml
# docker-compose.yml (mô phỏng)
services:
  langfuse:
    image: langfuse/langfuse:latest
  db:
    image: postgres:15
  clickhouse:
    image: clickhouse/clickhouse-server:latest
    mem_limit: 4g   # ClickHouse tiêu thụ RAM lớn
```

**Ưu điểm:**
- ClickHouse xử lý analytics traces nhanh, hỗ trợ dashboard phân tích phong phú
- Kiến trúc đúng chuẩn Langfuse production

**Nhược điểm:**
- Tốn tài nguyên (~4-8 GB RAM) – không phù hợp máy local yếu
- Backup phức tạp: phải đồng bộ 2 database
- DB vẫn nằm trong Docker → rủi ro bảo mật, khó audit cho ngân hàng

---

### Phương án C – External PostgreSQL *(KHUYẾN NGHỊ)*

```yaml
# docker-compose.yml (mô phỏng)
services:
  langfuse:
    image: langfuse/langfuse:latest
    environment:
      # Trỏ tới AWS RDS hoặc PostgreSQL server vật lý
      DATABASE_URL: postgresql://admin:secret@rds.rikkeipay.internal:5432/langfuse
      # DB không nằm trong Docker network
```

**Ưu điểm:**
- **Bảo mật cao nhất** – dữ liệu khách hàng lưu tại DB riêng, cô lập hoàn toàn với app
- **Backup tự động** – AWS RDS hỗ trợ automated backup, multi-AZ, point-in-time recovery
- **Downtime thấp** – chỉ restart container Langfuse khi cần, DB không ảnh hưởng
- **Tuân thủ compliance** – dễ kiểm toán (audit), đáp ứng yêu cầu ngân hàng/bảo hiểm

**Nhược điểm:**
- Phải cấu hình network/firewall để Docker kết nối được tới external DB
- Chi phí vận hành cao hơn (phí AWS RDS)
- Không có ClickHouse → analytics traces bị giới hạn (có thể kết hợp thêm nếu cần)

---

## 3. Lựa Chọn Tối Ưu

> ### Chọn **Phương án C – External PostgreSQL**

**Lý do:**

| Yêu cầu RikkeiPay | Phương án C đáp ứng |
|---|---|
| Bảo mật dữ liệu khách hàng tuyệt đối | DB tách khỏi Docker, do AWS/DBA quản lý |
| Kiểm soát chi phí lưu vết (Traces) | Có thể scale DB độc lập, không ảnh hưởng app |
| Giảm thiểu downtime | Chỉ restart app container, DB luôn online |
| Backup & Recovery | AWS RDS: automated backup, multi-AZ, PITR |

---

## 4. Rủi Ro Lớn Nhất Của Các Phương Án Bị Loại

### Phương án A – Rủi ro: **Mất dữ liệu & Không scale được**
> Dữ liệu traces ngân hàng lưu trong Docker volume → mất hoàn toàn nếu xóa container.  
> PostgreSQL không đủ hiệu năng khi có hàng triệu traces → hệ thống chậm, dashboard đóng băng.

### Phương án B – Rủi ro: **Tài nguyên và backup phức tạp**
> ClickHouse tiêu thụ RAM rất lớn, dễ gây OOM (Out of Memory) trên server nhỏ.  
> Phải đồng bộ backup 2 DB (PostgreSQL + ClickHouse) → vận hành phức tạp, dễ sai sót.  
> Vẫn **không giải quyết được vấn đề bảo mật** so với Phương án C vì DB vẫn trong Docker.

---

## 5. Kết Luận

```
RikkeiPay (Production Banking)
        │
        ├── Bảo mật & Compliance  → Phương án C (Production)
        ├── Chi phí dev/test       → Phương án A (Local Dev)
        └── Analytics nâng cao     → Phương án B (Staging/Data Team)
```

> **Khuyến nghị thực tế:**  
> - **Local Dev** → Dùng Phương án A (nhẹ, nhanh)  
> - **Production RikkeiPay** → Dùng Phương án C + bổ sung ClickHouse external nếu cần analytics mạnh

---

*Lession 10 – Bài 1 | RikkeiPay LLMOps | IT-213*
