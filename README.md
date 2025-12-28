# -醫院住院管理系統

## 🏥 住院管理系統 — 系統特色（System Features）
1. 採用分層式企業級系統架構
2. 支援完整住院流程生命週期


## 🏥功能
1.病房與床位資源管理
2.醫囑與治療流程管理
3.護理與臨床照護紀錄
4.帳務與保險結算整合
5.具備審計追蹤與安全性設計

## 系統架構
<img width="1024" height="1536" alt="ChatGPT Image 2025年12月28日 下午10_42_41" src="https://github.com/user-attachments/assets/377c4f5c-abd5-4792-ab6d-835359d1b6b0" />


）
## 📁 專案目錄
```
HospitalInpatientManagement/
├─ src/
│  ├─ Hospital.Api/                # ASP.NET Core Web API
│  │  ├─ Controllers/
│  │  ├─ Filters/
│  │  ├─ Middleware/
│  │  ├─ Program.cs
│  │  └─ appsettings.json
│  │
│  ├─ Hospital.Application/        # Application / Service Layer
│  │  ├─ Interfaces/
│  │  ├─ Services/
│  │  └─ DTOs/
│  │
│  ├─ Hospital.Domain/             # Domain Model
│  │  ├─ Entities/
│  │  ├─ Enums/
│  │  └─ ValueObjects/
│  │
│  ├─ Hospital.Infrastructure/     # EF Core / Repository
│  │  ├─ DbContexts/
│  │  ├─ Configurations/
│  │  └─ Repositories/
│  │
│  └─ Hospital.WinForms/           # WinForms Client
│     ├─ Forms/
│     └─ Services/                 # HttpClient 呼叫 API
│
└─ docs/                           # 文件 / UML / 架構圖

```

## 🧩 資料模型
<img width="1536" height="1024" alt="ChatGPT Image 2025年12月28日 下午10_47_33" src="https://github.com/user-attachments/assets/ad086757-9b4b-405b-83d6-6d0482bf0621" />
註：N=Many side of the relation

## 🧰 技術棧（Tech Stack）
### 一、後端技術

開發語言：C#

後端框架：ASP.NET Core Web API（.NET 7 / .NET 8）

系統架構模式：分層式架構（Layered Architecture）

設計模式：

Repository Pattern

Dependency Injection

物件關聯對應（ORM）：Entity Framework Core

資料傳輸模型：DTO（Data Transfer Object）

模型映射：AutoMapper

資料驗證：

內建 DataAnnotations

FluentValidation（可擴充）

### 二、資料庫技術

資料庫系統：MySQL

資料庫驅動：EF Core MySQL Provider

資料庫版本管理：EF Core Migrations

資料表設計

正規化結構

採主外鍵關聯

支援稽核紀錄（Audit Logs）

### 三、應用層與服務層技術

業務邏輯層（Service Layer）

Admission Service

Order Service

Billing Service

事件 / 工作流程（可擴充）

Domain Events

MediatR（可選）

### 四、前端與客戶端

桌面端：C# WinForms

API 通訊方式

HttpClient

JSON (System.Text.Json / Newtonsoft.Json)

### 五、系統記錄與監控

系統日誌（Logging）

Serilog

NLog

稽核日誌（Audit Log）

AuditLogService

AuditLogs 資料表

### 六、文件與測試

API 文件：Swagger / OpenAPI

單元測試（可擴充）：xUnit / NUnit

測試資料模擬：In-Memory Database

## 部署與擴充（可選）

容器化：Docker / Docker Compose

CI / CD Pipeline

GitHub Actions

Azure DevOps Pipelines

雲端架構（可擴充）

Azure

AWS
