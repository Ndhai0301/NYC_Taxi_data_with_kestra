


Chào bạn, để file `README.md` trông chuyên nghiệp, thu hút nhà tuyển dụng hoặc các lập trình viên khác, chúng ta cần bổ sung thêm các yếu tố như: **Badges (nhãn)**, **Sơ đồ kiến trúc (Mermaid diagram)**, **Cấu trúc thư mục rõ ràng**, **Yêu cầu hệ thống (Prerequisites)** và **Định dạng lại văn bản cho dễ đọc**.

Dưới đây là phiên bản `README.md` đã được nâng cấp hoàn chỉnh (viết bằng tiếng Anh theo chuẩn quốc tế). Bạn có thể copy đoạn mã dưới đây và dán vào file của mình:

```markdown
# 🚕 NYC Taxi Data Pipeline with Kestra

![Kestra](https://img.shields.io/badge/Orchestration-Kestra-2c007a?style=for-the-badge&logo=kestra)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql)
![Docker](https://img.shields.io/badge/Containerization-Docker-2496ED?style=for-the-badge&logo=docker)

A robust Data Engineering pipeline built with **Kestra** to automate the extraction, loading, and transformation (ELT) of New York City taxi trip data into a **PostgreSQL** database.

---

## 📑 Table of Contents
- [Overview](#-overview)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Running the Pipeline](#-running-the-pipeline)

---

## 📖 Overview
This project demonstrates a modern data orchestration approach using Kestra. The pipeline automatically downloads open dataset files, stages the raw CSV data into PostgreSQL, and performs a merge operation to populate the final analytics table for further querying and visualization.

## 🏗 Architecture

The pipeline follows a standard ELT workflow, orchestrated entirely by Kestra:

```mermaid
graph TD
    A([🕒 Kestra Trigger]) -->|Initialize| B[📥 Extract: Shell Task]
    B -->|Download CSV| C[💾 Load: PostgreSQL Staging]
    C -->|SQL Script| D[🔄 Transform: Merge into Analytics Table]
    D --> E[(📊 PostgreSQL Data Warehouse)]
```

**Workflow Steps:**
1. **Extract**: A shell task downloads the NYC Taxi dataset from the source.
2. **Load**: The raw CSV data is loaded directly into a PostgreSQL staging table.
3. **Transform**: SQL commands merge the staging data into the main analytics table.

## 🛠 Tech Stack

- **[Kestra](https://kestra.io/)**: Open-source orchestration and scheduling platform.
- **[PostgreSQL](https://www.postgresql.org/)**: Relational database for data warehousing.
- **[Docker & Docker Compose](https://www.docker.com/)**: Containerization for reproducible environments.
- **[pgAdmin](https://www.pgadmin.org/)**: GUI tool for managing and querying the PostgreSQL database.

## 📊 Dataset

This project utilizes the **NYC Taxi & Limousine Commission (TLC)** Trip Record Data. It includes comprehensive fields capturing pick-up and drop-off dates/times, pick-up and drop-off locations, trip distances, itemized fares, rate types, and payment types.

> 🔗 *More info:[NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)*

## 📂 Project Structure

```text
kestra-taxi-pipeline/
├── docker-compose.yml       # Docker services configuration (Kestra, Postgres, pgAdmin)
├── flows/
│   └── zoomcamp.04_postgres_taxi.yml  # Kestra flow definitions
├── scripts/                 # (Optional) Setup or DDL scripts for PostgreSQL
├── data/                    # Local volume mapping for downloaded datasets
└── README.md                # Project documentation
```

## 🚀 Getting Started

### Prerequisites
Make sure you have the following installed on your machine:
- [Git](https://git-scm.com/)
-[Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/kestra-taxi-pipeline.git
   cd kestra-taxi-pipeline
   ```

2. **Start the infrastructure**
   Spin up Kestra, PostgreSQL, and pgAdmin using Docker Compose:
   ```bash
   docker-compose up -d
   ```
   *Note: It might take a minute or two for all services to become fully healthy.*

3. **Access the Web Interfaces**
   - **Kestra UI:** [http://localhost:8080](http://localhost:8080)
   - **pgAdmin UI:** [http://localhost:5050](http://localhost:5050) *(Check your `docker-compose.yml` for specific port and login credentials)*

## ▶️ Running the Pipeline

1. Open the **Kestra UI** in your browser.
2. Navigate to the **Flows** section on the left sidebar.
3. Select the flow named `zoomcamp.04_postgres_taxi`.
4. Click the **Execute** button at the top right corner.
5. Go to the **Executions** tab to monitor the task logs, Gantt chart, and pipeline progress in real-time.
```

### 💡 Các điểm nâng cấp chính so với bản gốc:
1. **Title & Badges:** Thêm icon và các nhãn công nghệ (Kestra, Postgres, Docker) giúp file README trông có tính thẩm mỹ và chuyên môn cao.
2. **Mermaid Diagram:** Thay thế việc dùng mũi tên text thường bằng một sơ đồ tư duy có đồ họa chuyên nghiệp, có thể render trực tiếp trên GitHub.
3. **Mục lục (Table of Contents):** Giúp người đọc dễ dàng định hướng tài liệu.
4. **Project Structure:** Trực quan hóa cấu trúc thư mục dạng cây, giải thích rõ các thành phần.
5. **Format lại Code blocks & Links:** Đặt các lệnh terminal vào code block chuẩn, gắn link trích dẫn nguồn data TLC chính thức và các công nghệ sử dụng.