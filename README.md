# -醫院住院管理系統

## 系統目標

本系統旨在支援醫院住院照護流程，提供統一平台管理：

病患住院資料

病房與床位資源

醫囑與用藥流程

檢驗與影像檢查紀錄

護理與臨床紀錄

帳務與保險結算

系統日誌與審計追蹤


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


## 二、模組一：身分驗證與授權（Auth / User Module）
2.1 相關類別與資料表

User（Users）

Role（Roles）

UserRole（UserRoles）

AuthController

IAuthService, AuthService

ITokenProvider（JWT 實作）

接口
public interface IAuthService {
    Task<AuthResultDto> LoginAsync(string username, string password);
    Task LogoutAsync(string userId);
    Task<bool> HasPermission(string userId, string permission);
}
1

### 2.3 登入流程演算法

AuthController.Login 接收 LoginRequestDto（Username, Password）。

呼叫 AuthService.LoginAsync。

在 AuthService 中：

透過 UserRepository.GetByUsername 查詢使用者。

使用 PasswordHasher.Verify(password, user.PasswordHash) 檢核。

若失敗：

增加登入失敗次數，必要時鎖定帳號。

若成功：

讀取 UserRoles → Roles，取得權限集合。

呼叫 ITokenProvider.GenerateToken(user, roles) 產生 JWT。

寫入 AuditLog：登入成功或失敗。

回傳 AuthResultDto（Token, Expiration, UserBasicInfo）。

授權在 API 層透過 ASP.NET Core [Authorize(Roles="Doctor,Nurse")] 或 Policy 實作。

### 三、模組二：病人與住院管理（Patient & Admission Module）
3.1 類別與資料表

Patient（Patients）

PatientContact（PatientContacts）

Allergy（Allergies）

Admission（Admissions）

Diagnosis（Diagnoses）

Ward（Wards）

Bed（Beds）

BedTransfer（BedTransfers）

WardTransfer（WardTransfers）

對應服務與控制器：PatientsController, AdmissionsController, WardsController, BedsController

IPatientService, IAdmissionService, IWardService, IBedService

3.2 新增住院（Admit Patient）邏輯流程
3.2.1 前置條件

病人資料已存在（若無，先建立 Patient）。

有可用病房與床位。

3.2.2 流程步驟（演算法）
AdmitPatient(PatientId, PreferredWardId, AdmissionReason, OrderingDoctorId):

1. 取得病人資料 Patient = PatientRepository.GetById(PatientId)
   若不存在 → 拋出錯誤 "Patient not found"

2. 呼叫 BedService.AllocateBed(PreferredWardId):
   - 找出指定病房/科別中狀態為「Available」的床
   - 若無可用床 → 可回傳 null 或嘗試其他病房策略
   - 回傳 BedId

3. 若 BedId 為 null → 回傳 "No bed available"

4. 建立 Admission 實體:
   Admission = new Admission {
       PatientId = PatientId,
       AdmissionDate = Now,
       AdmissionReason = AdmissionReason,
       OrderingDoctorId = OrderingDoctorId,
       CurrentWardId = Bed.WardId,
       CurrentBedId = Bed.Id,
       Status = "Inpatient"
   }

5. 將 Bed 狀態改為 "Occupied"

6. 將 Admission 與 Bed 更新寫入資料庫（同一交易 Transaction）

7. 建立第一筆 Diagnosis（若已知道主要診斷）

8. 寫入 AuditLog (動作: "Admit Patient", 目標: Admission.Id)

9. 回傳 AdmissionDto（包含病房、床位資訊）

### 邏輯要點

原床變為「Cleaning」或「Available」。

新床變為「Occupied」。

在 BedTransfers 紀錄歷史。
TransferBed(AdmissionId, TargetBedId, OperatorId):

1. admission = AdmissionRepository.GetById(AdmissionId)
2. oldBedId = admission.CurrentBedId
3. 驗證 TargetBed 狀態 == "Available"
4. 更新 admission.CurrentBedId = TargetBedId
5. 更新 oldBed.Status -> "Cleaning" 或 "Available"
6. 更新 newBed.Status -> "Occupied"
7. 建立 BedTransfer 記錄:
   new BedTransfer {
       AdmissionId,
       FromBedId = oldBedId,
       ToBedId = TargetBedId,
       TransferTime = Now,
       OperatorId
   }
8. Transaction commit
9. 寫 AuditLog

## 測試
Test Scope（測試範圍）
<img width="447" height="697" alt="image" src="https://github.com/user-attachments/assets/5a915b5a-284a-454e-9287-17c1a9ab38e8" />


方法：
<img width="325" height="592" alt="image" src="https://github.com/user-attachments/assets/e8ba5e3f-5143-4f5f-9695-793e8b44acb9" />
