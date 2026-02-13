# เตรียมสัมภาษณ์งาน - Clinic POS Project

## สารบัญ

1. [ภาพรวม Project](#1-ภาพรวม-project)
2. [Tech Stack ทั้งหมดและเหตุผลที่เลือกใช้](#2-tech-stack-ทั้งหมดและเหตุผลที่เลือกใช้)
3. [Architecture แบบ Monolith API](#3-architecture-แบบ-monolith-api)
4. [JWT Authentication ทำงานอย่างไร](#4-jwt-authentication-ทำงานอย่างไร)
5. [Redis ใช้ทำอะไร](#5-redis-ใช้ทำอะไร)
6. [PostgreSQL และทำไมใช้ SQLite ใน Test](#6-postgresql-และทำไมใช้-sqlite-ใน-test)
7. [Database Schema - แต่ละ Table ทำหน้าที่อะไร](#7-database-schema---แต่ละ-table-ทำหน้าที่อะไร)
8. [Multi-Tenancy คืออะไร ทำงานอย่างไร](#8-multi-tenancy-คืออะไร-ทำงานอย่างไร)
9. [Testing ทำแบบไหน มีอะไรบ้าง](#9-testing-ทำแบบไหน-มีอะไรบ้าง)
10. [API Endpoints ทั้งหมด](#10-api-endpoints-ทั้งหมด)
11. [Frontend Architecture](#11-frontend-architecture)
12. [Docker และ Deployment](#12-docker-และ-deployment)
13. [Security ที่ใช้ในระบบ](#13-security-ที่ใช้ในระบบ)
14. [Trade-offs และข้อจำกัด](#14-trade-offs-และข้อจำกัด)
15. [คำถามที่อาจถูกถามในสัมภาษณ์](#15-คำถามที่อาจถูกถามในสัมภาษณ์)

---

## 1. ภาพรวม Project

### Project นี้คืออะไร?

**Clinic POS** คือระบบจัดการข้อมูลคลินิก (Clinic Management System) แบบ **Multi-tenant** หมายความว่าระบบเดียวสามารถรองรับหลายคลินิก (หลายองค์กร) โดยข้อมูลของแต่ละคลินิกจะแยกจากกันอย่างสมบูรณ์

### สถาปัตยกรรมภาพรวม

```
┌──────────────┐      ┌───────────────┐      ┌─────────────┐
│  Next.js 16   │─────▶│  .NET 10 API  │─────▶│ PostgreSQL  │
│  (Frontend)   │      │  (Backend)    │─────▶│   Redis     │
│  Port 3001    │      │  Port 5001    │─────▶│  RabbitMQ   │
└──────────────┘      └───────────────┘      └─────────────┘
```

### ตัวเลขสำคัญ

| รายการ | จำนวน |
|--------|-------|
| จำนวนบรรทัด Backend (C#) | ~751 บรรทัด |
| จำนวนบรรทัด Frontend (TypeScript/TSX) | ~1,587 บรรทัด |
| จำนวนบรรทัด Tests | ~221 บรรทัด |
| จำนวน API Endpoints | 9 endpoints |
| จำนวน Database Tables | 5 tables |
| จำนวน Integration Tests | 4 tests |

---

## 2. Tech Stack ทั้งหมดและเหตุผลที่เลือกใช้

### Backend

| เทคโนโลยี | Version | ทำไมถึงเลือกใช้ |
|-----------|---------|-----------------|
| **.NET 10** (ASP.NET Core) | 10.0 | Framework หลักสำหรับ Web API มี performance สูง, มี built-in DI (Dependency Injection), middleware pipeline ที่ยืดหยุ่น และ ecosystem ที่สมบูรณ์ |
| **C#** | 13 | ภาษาหลักของ .NET มี type safety, nullable reference types ช่วยป้องกัน null reference bugs |
| **Entity Framework Core** | 10.0.3 | ORM (Object-Relational Mapping) ช่วยจัดการ database โดยไม่ต้องเขียน SQL ตรงๆ รองรับ Migration, Global Query Filter สำหรับ multi-tenancy |
| **PostgreSQL** | 17 | Relational database หลัก เลือกใช้เพราะ open-source, มี performance ดี, รองรับ concurrent access ได้ดี |
| **Redis** | 7 | In-memory cache สำหรับเก็บข้อมูลชั่วคราว ลด load ของ database |
| **RabbitMQ** | 4 | Message broker สำหรับ asynchronous communication (ติดตั้งไว้แต่ยังไม่ได้ใช้งานจริง เตรียมไว้สำหรับ feature ในอนาคต) |
| **JWT** | - | Token-based authentication สำหรับระบุตัวตนผู้ใช้ |

### Frontend

| เทคโนโลยี | Version | ทำไมถึงเลือกใช้ |
|-----------|---------|-----------------|
| **Next.js** | 16.1.6 | React framework ที่มี App Router, Server-Side Rendering (SSR), ช่วยเรื่อง SEO และ performance |
| **React** | 19.2.3 | UI library หลัก ใช้ component-based architecture ทำให้ reuse code ได้ง่าย |
| **TypeScript** | 5.x | JavaScript + type safety ช่วยจับ bug ตอน compile time |
| **Tailwind CSS** | 4 | Utility-first CSS framework เขียน style ได้เร็ว ไม่ต้องสร้าง CSS file แยก |

### Infrastructure

| เทคโนโลยี | ทำไมถึงเลือกใช้ |
|-----------|-----------------|
| **Docker** | Containerization ทำให้ deploy ได้ง่าย ทุกคนในทีมใช้ environment เดียวกัน |
| **Docker Compose** | Orchestrate หลาย services (5 containers) ด้วยคำสั่งเดียว |

---

## 3. Architecture แบบ Monolith API

### Monolith API คืออะไร?

**Monolith** คือ architecture pattern ที่ทุกส่วนของ backend อยู่ใน **codebase เดียว** และ deploy เป็น **application เดียว** ตรงข้ามกับ Microservices ที่แยกแต่ละ service ออกเป็น application อิสระ

### ทำไมถึงเลือก Monolith ไม่ใช้ Microservices?

| เหตุผล | คำอธิบาย |
|--------|----------|
| **ความง่ายในการพัฒนา** | ทีมเล็กสามารถจัดการ codebase เดียวได้ง่ายกว่า ไม่ต้องจัดการ inter-service communication |
| **ลด complexity** | ไม่ต้องจัดการ service discovery, distributed transactions, หรือ eventual consistency |
| **Deploy ง่าย** | Deploy container เดียว ไม่ต้อง coordinate หลาย services |
| **Debug ง่าย** | Error stack trace อยู่ใน process เดียว ไม่ต้อง trace ข้าม services |
| **เหมาะกับขนาด project** | Project นี้ยังไม่ใหญ่พอที่จะต้อง scale แยก service |

### โครงสร้างภายใน Monolith (Clean Architecture แบบง่าย)

```
ClinicPos.Api/
├── Controllers/          # รับ HTTP request, ส่ง response (Presentation Layer)
│   ├── AuthController    # จัดการ login, register, user management
│   ├── PatientsController # จัดการข้อมูลคนไข้
│   └── BranchesController # จัดการข้อมูลสาขา
├── Application/          # DTOs (Data Transfer Objects)
│   └── Dtos/             # กำหนดรูปแบบข้อมูลที่รับ-ส่ง
├── Domain/               # Business entities (Domain Layer)
│   └── Entities/         # Patient, User, Tenant, Branch, UserBranch
└── Infrastructure/       # External services (Infrastructure Layer)
    └── Data/             # DbContext, Migrations, Seeder
```

### เมื่อไหร่ควร migrate ไป Microservices?

- เมื่อทีมใหญ่ขึ้นจนต้องแบ่ง team ownership
- เมื่อบาง feature ต้อง scale independently (เช่น การนัดหมายอาจมี traffic สูงกว่าส่วนอื่น)
- เมื่อต้องการใช้เทคโนโลยีที่แตกต่างกันในแต่ละส่วน

---

## 4. JWT Authentication ทำงานอย่างไร

### JWT (JSON Web Token) คืออะไร?

JWT เป็น **token-based authentication** ที่ encode ข้อมูลผู้ใช้ลงใน token แล้วส่งไปกับทุก request แทนที่จะต้องเก็บ session ใน server

### Flow การทำงาน

```
1. ผู้ใช้ส่ง Login Request
   POST /auth/login
   Body: { username: "admin@aura", password: "Admin123!", tenantCode: "AURA" }

2. Server ตรวจสอบ
   - ค้นหา Tenant ที่มี Code = "AURA"
   - ค้นหา User ที่มี Username = "admin@aura" และอยู่ใน Tenant นั้น
   - ตรวจ password hash ตรงกันไหม (PBKDF2-SHA256)

3. สร้าง JWT Token
   - ใส่ข้อมูล (Claims) ลงใน token
   - เซ็น token ด้วย secret key (HS256)
   - กำหนดอายุ 8 ชั่วโมง

4. ส่ง Token กลับ
   Response: { token: "eyJhbGciOiJIUzI1NiIs...", fullName: "Admin AURA", role: "Admin" }

5. Frontend เก็บ Token
   - เก็บใน sessionStorage ของ browser

6. ทุก Request ต่อจากนี้
   Header: Authorization: Bearer eyJhbGciOiJIUzI1NiIs...

7. Server ตรวจสอบ Token ทุกครั้ง
   - ตรวจ signature ถูกต้อง?
   - token หมดอายุหรือยัง?
   - ดึง Claims ออกมาใช้ (TenantId, Role, BranchIds)
```

### Claims ที่อยู่ใน JWT Token

```csharp
// Claims คือข้อมูลที่ฝังอยู่ใน Token
new Claim(JwtRegisteredClaimNames.Sub, user.Id.ToString()),     // User ID
new Claim(ClaimTypes.Name, user.Username),                       // Username
new Claim(ClaimTypes.Role, user.Role),                          // Role: Admin/User/Viewer
new Claim("TenantId", user.TenantId.ToString()),                // Tenant ที่สังกัด
new Claim("BranchIds", string.Join(",", branchIds)),            // สาขาที่มีสิทธิ์เข้าถึง
new Claim(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString()) // Token ID (unique)
```

### การตั้งค่า JWT

```json
{
  "Jwt": {
    "Key": "ClinicPosDefaultSecretKey_MustBeAtLeast32Bytes!",  // Secret key สำหรับเซ็น token
    "Issuer": "ClinicPos",     // ผู้ออก token
    "Audience": "ClinicPos"    // ผู้รับ token
  }
}
```

- **Algorithm:** HS256 (HMAC-SHA256) - symmetric key signing
- **Expiry:** 8 ชั่วโมง
- **Key ต้องยาวอย่างน้อย 32 bytes** (256 bits)

### ทำไมถึงใช้ JWT ไม่ใช้ Session-based Auth?

| JWT | Session-based |
|-----|---------------|
| **Stateless** - server ไม่ต้องเก็บ session | **Stateful** - server ต้องเก็บ session ใน memory/DB |
| **Scale ง่าย** - token มีข้อมูลครบในตัว | ต้องมี shared session store เมื่อมีหลาย servers |
| **เหมาะกับ API** - ส่ง token ใน header ได้เลย | ต้องจัดการ cookies |
| **ข้อเสีย:** ไม่สามารถ revoke ได้ทันที | สามารถ invalidate session ได้ทันที |

### Role-Based Access Control (RBAC)

| Action | Admin | User | Viewer |
|--------|:-----:|:----:|:------:|
| ดูข้อมูลคนไข้ | ✅ | ✅ | ✅ |
| สร้างคนไข้ใหม่ | ✅ | ✅ | ❌ (403 Forbidden) |
| สร้าง User ใหม่ | ✅ | ❌ (403) | ❌ (403) |
| เปลี่ยน Role | ✅ | ❌ (403) | ❌ (403) |
| เพิ่มสิทธิ์สาขา | ✅ | ❌ (403) | ❌ (403) |

### การ Hash Password

```csharp
// ขั้นตอนการ Hash Password (ไม่ได้เก็บ password จริงๆ)
var salt = RandomNumberGenerator.GetBytes(16);         // สร้าง salt สุ่ม 16 bytes
var hash = Rfc2898DeriveBytes.Pbkdf2(
    password,                    // password ที่ผู้ใช้กรอก
    salt,                        // salt ที่สุ่มมา
    100_000,                     // ทำซ้ำ 100,000 รอบ (ป้องกัน brute force)
    HashAlgorithmName.SHA256,    // ใช้ SHA256
    32                           // output ยาว 32 bytes
);
// เก็บเป็น: "{base64_salt}.{base64_hash}"
```

**ทำไมถึงใช้ PBKDF2?**
- มี salt ป้องกัน rainbow table attack
- ทำซ้ำ 100,000 รอบ ทำให้ brute force ช้ามาก
- เป็น algorithm ที่ OWASP แนะนำ

---

## 5. Redis ใช้ทำอะไร

### Redis คืออะไร?

Redis เป็น **in-memory data store** คือฐานข้อมูลที่เก็บข้อมูลใน RAM ทำให้อ่านข้อมูลได้เร็วมาก (microseconds) ใช้เป็น **cache layer** อยู่ระหว่าง API กับ Database

### ทำไมถึงต้องใช้ Redis?

```
ไม่มี Redis:
Client ──▶ API ──▶ PostgreSQL (ช้ากว่า, ทุก request ต้อง query DB)

มี Redis:
Client ──▶ API ──▶ Redis (เร็วมาก, cache hit)
                 ──▶ PostgreSQL (เฉพาะเมื่อ cache miss)
```

**ประโยชน์:**
- **ลด load ของ Database** - ไม่ต้อง query ซ้ำข้อมูลเดิม
- **Response เร็วขึ้น** - อ่านจาก memory เร็วกว่าอ่านจาก disk
- **รองรับ traffic สูง** - database ไม่ถูก overwhelm

### วิธีการทำงานใน Project นี้

#### Cache Key Strategy (รูปแบบ Key)

```
tenant:{tenantId}:patients:list:{branchId|all}
```

**ตัวอย่าง:**
```
ClinicPos:tenant:11111111-...:patients:list:all           # รายชื่อคนไข้ทั้งหมดของ tenant
ClinicPos:tenant:11111111-...:patients:list:aaaa0000-...  # รายชื่อคนไข้เฉพาะสาขา
```

**ทำไม key ต้องมี TenantId?** เพื่อป้องกัน **cache poisoning** - ข้อมูลของคลินิก A จะไม่ปนกับคลินิก B

#### Read-Through Cache Pattern

```csharp
// เมื่อมี GET /patients request เข้ามา
// 1. ลองอ่านจาก Redis ก่อน
var cached = await _cache.GetStringAsync(cacheKey);
if (cached != null)
    return Ok(JsonSerializer.Deserialize<List<PatientResponse>>(cached));  // Cache HIT!

// 2. ถ้าไม่มีใน Redis (Cache MISS) → query จาก Database
var patients = await query.ToListAsync();

// 3. เก็บผลลัพธ์ลง Redis สำหรับครั้งถัดไป
await _cache.SetStringAsync(cacheKey, JsonSerializer.Serialize(patients),
    new DistributedCacheEntryOptions
    {
        AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5)  // หมดอายุใน 5 นาที
    });
```

#### Cache Invalidation (ล้าง Cache เมื่อข้อมูลเปลี่ยน)

```csharp
// เมื่อสร้างคนไข้ใหม่ (POST /patients) → ล้าง cache ที่เกี่ยวข้อง
await InvalidateCacheAsync(tenantId.Value, patient.PrimaryBranchId);

// ล้าง 2 keys:
// 1. tenant:{id}:patients:list:all          (รายการทั้งหมด)
// 2. tenant:{id}:patients:list:{branchId}   (รายการเฉพาะสาขา ถ้ามี)
```

**ทำไมต้อง invalidate?** ถ้าไม่ล้าง cache เมื่อข้อมูลเปลี่ยน ผู้ใช้จะเห็นข้อมูลเก่า (stale data) อีก 5 นาที

### TTL (Time-To-Live)

- **กำหนดไว้ 5 นาที** - cache จะหมดอายุอัตโนมัติ
- **ทำไม 5 นาที?** เป็น balance ระหว่าง performance (cache hit rate) กับ data freshness

---

## 6. PostgreSQL และทำไมใช้ SQLite ใน Test

### ทำไมเลือก PostgreSQL เป็น Database หลัก?

| เหตุผล | คำอธิบาย |
|--------|----------|
| **Open-source** | ไม่มีค่า license ต่างจาก SQL Server |
| **Performance สูง** | จัดการ concurrent read/write ได้ดี |
| **ACID compliant** | ข้อมูล consistent เสมอ |
| **Rich features** | รองรับ JSON, full-text search, indexing ที่หลากหลาย |
| **Community ใหญ่** | มี ecosystem และ tooling สมบูรณ์ |

### ทำไมใช้ SQLite ใน Test แทน PostgreSQL?

```csharp
// ใน Test ใช้ SQLite in-memory แทน PostgreSQL
var connString = $"DataSource={dbName};Mode=Memory;Cache=Shared";
```

| เหตุผล | คำอธิบาย |
|--------|----------|
| **เร็วมาก** | อยู่ใน memory ไม่ต้อง I/O disk |
| **ไม่ต้องติดตั้ง** | ไม่ต้องมี PostgreSQL server ตอนรัน test |
| **แยก test ได้** | แต่ละ test class ใช้ DB ของตัวเอง ไม่มีข้อมูลปน |
| **CI/CD ง่าย** | ไม่ต้อง setup database service ใน pipeline |
| **ข้อเสีย** | SQL syntax อาจต่างจาก PostgreSQL เล็กน้อย (เช่น ไม่รองรับบาง function) |

### ทางเลือกอื่นที่ดีกว่า (สำหรับตอบสัมภาษณ์)

- **TestContainers** - รัน PostgreSQL จริงใน Docker container ตอน test ได้ผลลัพธ์ที่ตรงกับ production มากกว่า แต่ช้ากว่า SQLite

---

## 7. Database Schema - แต่ละ Table ทำหน้าที่อะไร

### Entity Relationship Diagram

```
┌──────────┐       ┌──────────┐       ┌──────────────┐
│  Tenant  │──1:N─▶│  Branch  │◀──N:1─│   Patient    │
│ (คลินิก)  │       │  (สาขา)  │       │  (คนไข้)     │
└──────────┘       └──────────┘       └──────────────┘
     │                  │
     │1:N               │
     ▼                  │
┌──────────┐       ┌──────────────┐
│   User   │──N:M─▶│  UserBranch  │
│ (ผู้ใช้)   │       │  (สิทธิ์สาขา) │
└──────────┘       └──────────────┘
```

### 1. Tenants (คลินิก/องค์กร)

**หน้าที่:** เก็บข้อมูลคลินิกแต่ละแห่ง เป็น root entity ของระบบ Multi-tenant

| Column | Type | คำอธิบาย |
|--------|------|----------|
| `Id` | Guid (PK) | รหัสคลินิก |
| `Code` | string(10) UNIQUE | รหัสย่อ เช่น "AURA", "SLM" (ใช้ตอน login) |
| `Name` | string(200) | ชื่อเต็ม เช่น "Aura Clinic Bangkok" |
| `CreatedAt` | DateTime | วันที่สร้าง |

**ทำไมต้องมี Table นี้?** เป็นหัวใจของระบบ Multi-tenant ทุก table อื่นจะอ้างอิงกลับมาที่ Tenant เพื่อแยกข้อมูลแต่ละคลินิก

### 2. Branches (สาขา)

**หน้าที่:** เก็บข้อมูลสาขาของแต่ละคลินิก (1 คลินิกมีได้หลายสาขา)

| Column | Type | คำอธิบาย |
|--------|------|----------|
| `Id` | Guid (PK) | รหัสสาขา |
| `TenantId` | Guid (FK → Tenants) | คลินิกที่สังกัด |
| `Name` | string(200) | ชื่อสาขา เช่น "สาขาสยาม" |
| `Address` | string(500)? | ที่อยู่ (optional) |
| `PhoneNumber` | string(50)? | เบอร์โทร (optional) |
| `CreatedAt` | DateTime | วันที่สร้าง |

**Cascade Delete:** ถ้าลบ Tenant → สาขาทั้งหมดจะถูกลบตาม

### 3. Users (ผู้ใช้ระบบ)

**หน้าที่:** เก็บข้อมูลผู้ใช้ (พนักงาน/admin) ของแต่ละคลินิก

| Column | Type | คำอธิบาย |
|--------|------|----------|
| `Id` | Guid (PK) | รหัสผู้ใช้ |
| `TenantId` | Guid (FK → Tenants) | คลินิกที่สังกัด |
| `Username` | string(100) UNIQUE | ชื่อผู้ใช้ (unique ทั้งระบบ) |
| `PasswordHash` | string(200) | password ที่ hash แล้ว (PBKDF2-SHA256) |
| `FullName` | string(200) | ชื่อ-นามสกุล |
| `Role` | string(20) | สิทธิ์: "Admin", "User", "Viewer" |
| `CreatedAt` | DateTime | วันที่สร้าง |

**Index:** `IX_Users_Username` (UNIQUE) - ค้นหา username ได้เร็ว

### 4. UserBranches (สิทธิ์เข้าถึงสาขา)

**หน้าที่:** Junction table สำหรับ Many-to-Many ระหว่าง User กับ Branch (ผู้ใช้ 1 คนเข้าได้หลายสาขา, สาขา 1 แห่งมีได้หลายผู้ใช้)

| Column | Type | คำอธิบาย |
|--------|------|----------|
| `Id` | Guid (PK) | รหัส |
| `UserId` | Guid (FK → Users) | ผู้ใช้ |
| `BranchId` | Guid (FK → Branches) | สาขา |

**Unique Index:** `IX_UserBranches_UserId_BranchId` - ป้องกันการเพิ่มซ้ำ

**ทำไมต้อง Many-to-Many?** เพราะ Admin อาจดูแลหลายสาขา ขณะที่พนักงานทั่วไปอาจดูแลแค่สาขาเดียว

### 5. Patients (คนไข้)

**หน้าที่:** เก็บข้อมูลคนไข้ของแต่ละคลินิก

| Column | Type | คำอธิบาย |
|--------|------|----------|
| `Id` | Guid (PK) | รหัสคนไข้ |
| `TenantId` | Guid (FK → Tenants) | คลินิกที่สังกัด |
| `FirstName` | string(200) | ชื่อ |
| `LastName` | string(200) | นามสกุล |
| `PhoneNumber` | string(50) | เบอร์โทร |
| `PrimaryBranchId` | Guid? (FK → Branches) | สาขาหลัก (optional, SET NULL ถ้าลบสาขา) |
| `CreatedAt` | DateTime | วันที่สร้าง |

**Unique Index:** `IX_Patients_TenantId_PhoneNumber` - เบอร์โทรต้องไม่ซ้ำภายในคลินิกเดียวกัน (แต่คลินิกต่างกันซ้ำได้)

**Global Query Filter:**
```csharp
// EF Core จะเพิ่ม WHERE TenantId = @currentTenantId อัตโนมัติทุกครั้งที่ query
modelBuilder.Entity<Patient>().HasQueryFilter(p => p.TenantId == tenantId);
```

### ข้อมูลตัวอย่างที่ Seed ไว้

**คลินิก Aura (Code: AURA)**
- สาขา: Siam Branch, Thonglor Branch
- ผู้ใช้:
  - `admin@aura` / `Admin123!` → Role: Admin (เข้าได้ทุกสาขา)
  - `user@aura` / `User123!` → Role: User (เข้าได้เฉพาะ Siam)
  - `viewer@aura` / `Viewer123!` → Role: Viewer (เข้าได้เฉพาะ Thonglor)
- คนไข้ตัวอย่าง: 3 คน (ชื่อไทย)

**คลินิก Silom (Code: SLM)**
- สาขา: Silom Main, Sathorn Branch
- ผู้ใช้: `admin@silom` / `Admin123!` → Role: Admin

---

## 8. Multi-Tenancy คืออะไร ทำงานอย่างไร

### Multi-Tenancy คืออะไร?

**Multi-tenancy** คือ architecture pattern ที่ระบบเดียวรองรับหลายองค์กร (tenant) โดยแต่ละองค์กรจะมองเห็นเฉพาะข้อมูลของตัวเอง

### รูปแบบ Multi-Tenancy

| รูปแบบ | คำอธิบาย | Project นี้ใช้? |
|--------|----------|:---------------:|
| **Database per Tenant** | แต่ละ tenant มี database แยก | ❌ |
| **Schema per Tenant** | แต่ละ tenant มี schema แยกใน DB เดียว | ❌ |
| **Shared Database, Shared Schema** | ทุก tenant ใช้ table เดียวกัน แยกด้วย TenantId | ✅ |

### ทำไมเลือก Shared Schema?

- **ง่ายที่สุดในการจัดการ** - migration ครั้งเดียวใช้ได้ทุก tenant
- **ประหยัด resource** - ไม่ต้องสร้าง DB/Schema หลายตัว
- **เหมาะกับ project ขนาดเล็ก-กลาง**
- **ข้อเสีย:** ต้องระวังเรื่อง data isolation มากเป็นพิเศษ

### วิธีป้องกัน Data Leak ระหว่าง Tenant

#### 1. Global Query Filter (EF Core)

```csharp
// ใน DbContext - เพิ่ม filter อัตโนมัติทุกครั้งที่ query Patient
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    var tenantId = _tenantContext.TenantId;
    modelBuilder.Entity<Patient>()
        .HasQueryFilter(p => p.TenantId == tenantId);
}
```

**ผลลัพธ์:** ทุก query ของ Patient จะถูกเพิ่ม `WHERE TenantId = @currentTenantId` โดยอัตโนมัติ ไม่มีทางที่ Tenant A จะ query เห็นข้อมูลของ Tenant B

#### 2. Tenant Context (Claim-based)

```csharp
// ดึง TenantId จาก JWT Token ของผู้ใช้ที่ login
public class HttpTenantContext : ITenantContext
{
    public Guid? TenantId
    {
        get
        {
            var claim = _httpContextAccessor.HttpContext?.User
                .FindFirst("TenantId")?.Value;
            return Guid.TryParse(claim, out var id) ? id : null;
        }
    }
}
```

#### 3. Test ยืนยันว่า Tenant Isolation ทำงาน

```csharp
// Test: Tenant 1 สร้างคนไข้ → Tenant 2 ต้องมองไม่เห็น
[Fact]
public async Task Tenant1_Cannot_See_Tenant2_Patients()
```

---

## 9. Testing ทำแบบไหน มีอะไรบ้าง

### Test Framework ที่ใช้

| เทคโนโลยี | หน้าที่ |
|-----------|--------|
| **xUnit** | Test framework หลัก (เทียบเท่า JUnit ใน Java) |
| **WebApplicationFactory** | สร้าง test server จำลอง ทดสอบ API จริงๆ โดยไม่ต้อง deploy |
| **SQLite in-memory** | Database จำลอง สำหรับ test |
| **MemoryCache** | แทน Redis ใน test (ไม่ต้องมี Redis server จริง) |

### ประเภท Test: Integration Test

Project นี้ใช้ **Integration Test** ไม่ใช่ Unit Test

| Unit Test | Integration Test (ที่ใช้ใน project นี้) |
|-----------|----------------------------------------|
| ทดสอบ function เดียว | ทดสอบทั้ง pipeline (HTTP → Controller → DB) |
| Mock dependencies | ใช้ของจริง (แค่เปลี่ยน DB เป็น SQLite) |
| เร็วมาก | ช้ากว่าเล็กน้อย แต่ครอบคลุมมากกว่า |

### Test ทั้ง 4 ตัวที่มี

#### Test 1: Tenant Isolation (การแยกข้อมูลระหว่างคลินิก)

```csharp
[Fact]
public async Task Tenant1_Cannot_See_Tenant2_Patients()
```

**ทดสอบอะไร:** Login เป็น Tenant 1 → สร้างคนไข้ → Login เป็น Tenant 2 → ยืนยันว่า Tenant 2 มองไม่เห็นคนไข้ของ Tenant 1

**ทำไมสำคัญ:** ถ้า test นี้ fail แปลว่าข้อมูลรั่วระหว่างคลินิก ซึ่งเป็นปัญหาร้ายแรง

#### Test 2: Duplicate Phone Prevention (ป้องกันเบอร์ซ้ำ)

```csharp
[Fact]
public async Task Duplicate_Phone_Within_Same_Tenant_Returns_409()
```

**ทดสอบอะไร:** สร้างคนไข้ด้วยเบอร์ "0999000999" → สร้างอีกคนด้วยเบอร์เดียวกัน → ต้องได้ 409 Conflict

**ทำไมสำคัญ:** ป้องกันข้อมูลซ้ำในระบบ (data integrity)

#### Test 3: Authentication (การยืนยันตัวตน)

```csharp
[Fact]
public async Task Unauthenticated_Request_Returns_401()
```

**ทดสอบอะไร:** ส่ง request โดยไม่มี Authorization header → ต้องได้ 401 Unauthorized

**ทำไมสำคัญ:** ยืนยันว่า API ไม่เปิดให้คนที่ไม่ได้ login เข้าถึงได้

#### Test 4: Authorization (การตรวจสอบสิทธิ์)

```csharp
[Fact]
public async Task Viewer_Cannot_Create_Patient()
```

**ทดสอบอะไร:** Login เป็น Viewer → พยายามสร้างคนไข้ → ต้องได้ 403 Forbidden

**ทำไมสำคัญ:** ยืนยันว่า RBAC ทำงานถูกต้อง คนที่ไม่มีสิทธิ์สร้างข้อมูลไม่ได้

### WebApplicationFactory ทำงานอย่างไร

```csharp
public class TestWebApplicationFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // 1. เอา PostgreSQL ออก → ใส่ SQLite in-memory แทน
            // 2. เอา Redis ออก → ใส่ MemoryCache แทน
            // 3. เอา RabbitMQ health check ออก
            // 4. สร้าง database + seed ข้อมูลทดสอบ
        });
    }
}
```

**ข้อดีของ approach นี้:**
- ทดสอบ API จริงๆ ไม่ต้อง mock controller
- ใช้ middleware จริง (authentication, authorization)
- เปลี่ยนแค่ infrastructure (DB, cache) เท่านั้น

### วิธีรัน Test

```bash
cd src/backend
dotnet test ClinicPos.Tests
```

---

## 10. API Endpoints ทั้งหมด

### Authentication Endpoints

| Method | Path | สิทธิ์ | คำอธิบาย |
|--------|------|--------|----------|
| `GET` | `/auth/tenants` | **Public** | ดูรายชื่อคลินิกทั้งหมด (สำหรับหน้า login) |
| `POST` | `/auth/register` | **Public** | ลงทะเบียนผู้ใช้ใหม่ (ต้องระบุ tenantCode) |
| `POST` | `/auth/login` | **Public** | เข้าสู่ระบบ → ได้ JWT Token กลับ |
| `POST` | `/auth/users` | **Admin only** | สร้างผู้ใช้ใหม่ใน tenant เดียวกัน |
| `PUT` | `/auth/users/{id}/role` | **Admin only** | เปลี่ยน role ของผู้ใช้ |
| `POST` | `/auth/users/{id}/branches` | **Admin only** | เพิ่มสิทธิ์เข้าถึงสาขาให้ผู้ใช้ |
| `PUT` | `/auth/users/{id}/tenant` | **Admin only** | ย้ายผู้ใช้ไปคลินิกอื่น |

### Patient Endpoints

| Method | Path | สิทธิ์ | คำอธิบาย |
|--------|------|--------|----------|
| `POST` | `/patients` | **Admin, User** | สร้างข้อมูลคนไข้ใหม่ |
| `GET` | `/patients?branchId={id}` | **Admin, User, Viewer** | ดูรายชื่อคนไข้ (กรองตามสาขาได้) |

### Branch Endpoints

| Method | Path | สิทธิ์ | คำอธิบาย |
|--------|------|--------|----------|
| `GET` | `/branches` | **Authenticated** | ดูสาขาทั้งหมดของคลินิกตัวเอง |

### Health Check

| Method | Path | สิทธิ์ | คำอธิบาย |
|--------|------|--------|----------|
| `GET` | `/health` | **Public** | ตรวจสถานะ database, Redis, RabbitMQ |

---

## 11. Frontend Architecture

### โครงสร้าง

```
frontend/src/
├── app/                    # Next.js App Router (file-based routing)
│   ├── layout.tsx          # Root layout (ครอบทุกหน้า)
│   ├── login/              # หน้า Login
│   │   └── page.tsx
│   └── (admin)/            # Route Group สำหรับหน้าที่ต้อง login
│       ├── layout.tsx      # Layout มี Sidebar + Navbar
│       ├── dashboard/      # หน้า Dashboard
│       │   └── page.tsx
│       └── patients/       # หน้าจัดการคนไข้
│           └── page.tsx
├── components/
│   ├── layout/             # Navbar, Sidebar
│   ├── patients/           # PatientTable, PatientFormModal
│   └── ui/                 # Reusable UI: Button, Input, Modal, Card, Badge, etc.
└── lib/
    ├── api.ts              # API client (fetch wrapper + error handling)
    ├── auth.ts             # Session management (sessionStorage)
    ├── types.ts            # TypeScript interfaces
    └── constants.ts        # ค่าคงที่
```

### ทำไมใช้ Next.js App Router?

- **File-based routing** - สร้าง folder = สร้าง route
- **Route Groups** - `(admin)` จัดกลุ่ม route ที่ต้อง login โดยไม่ส่งผลต่อ URL
- **Server Components** - render บน server ลด JavaScript ที่ส่งไป client
- **Layout system** - share layout (Sidebar, Navbar) ระหว่าง pages

### Design System

- สี primary: `#00B6D6` (ฟ้าอ่อนแบบคลินิก)
- UI components สร้างเอง: Button, Input, Modal, Card, Badge, SearchInput
- Responsive design ด้วย Tailwind CSS

---

## 12. Docker และ Deployment

### Docker Compose Services (5 containers)

```yaml
services:
  postgres:     # Database หลัก - Port 5432
  redis:        # Cache - Port 6379
  rabbitmq:     # Message broker - Port 5672, 15672 (management UI)
  backend:      # .NET API - Port 5001 → 5000
  frontend:     # Next.js - Port 3001 → 3000
```

### วิธี Deploy

```bash
# สั่งเดียวจบ
docker compose up --build
```

**สิ่งที่เกิดขึ้น:**
1. Build frontend image (Node 22 Alpine, multi-stage)
2. Build backend image (.NET 10 SDK → Runtime, multi-stage)
3. Start PostgreSQL → รอ health check ผ่าน
4. Start Redis → รอ health check ผ่าน
5. Start RabbitMQ → รอ health check ผ่าน
6. Start Backend → run migration + seed data
7. Start Frontend → เชื่อมต่อ Backend

### Multi-Stage Build คืออะไร?

```dockerfile
# Stage 1: Build (ใช้ SDK image ใหญ่)
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
# ... compile code ...

# Stage 2: Runtime (ใช้ image เล็ก)
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
# ... copy แค่ output ที่ compile แล้ว ...
```

**ประโยชน์:** Image สุดท้ายมีขนาดเล็กมาก เพราะไม่มี SDK, source code, หรือ build tools

---

## 13. Security ที่ใช้ในระบบ

| มาตรการ | รายละเอียด |
|---------|-----------|
| **Password Hashing** | PBKDF2-SHA256, 100,000 iterations, random salt 16 bytes |
| **JWT Token** | HS256 signing, 8-hour expiry, claims-based |
| **RBAC** | 3 roles (Admin, User, Viewer) ด้วย Authorization Policies |
| **Tenant Isolation** | Global Query Filter + JWT TenantId claim |
| **Unique Constraints** | Phone per tenant, Username globally unique |
| **Input Validation** | Data Annotations ([Required], [MaxLength], etc.) |
| **Health Checks** | Monitor DB, Redis, RabbitMQ status |
| **CORS** | ตั้งค่า AllowAnyOrigin (ควรจำกัดใน production) |

### สิ่งที่ควรปรับปรุงสำหรับ Production (ตอบสัมภาษณ์ได้)

- เปลี่ยน JWT key เป็น key ที่ยาวและสุ่มจริงๆ
- ใช้ httpOnly cookie แทน sessionStorage สำหรับ token
- จำกัด CORS ให้เฉพาะ domain ที่อนุญาต
- เพิ่ม rate limiting
- เพิ่ม HTTPS
- ใช้ environment variables สำหรับ secrets ไม่ hardcode ใน config

---

## 14. Trade-offs และข้อจำกัด

### Design Decisions ที่ควรเข้าใจ

| Decision | ทางเลือก | เหตุผลที่เลือก |
|----------|----------|---------------|
| **Monolith** vs Microservices | Microservices | ง่ายกว่า, เหมาะกับทีมเล็กและ project ระยะแรก |
| **Shared Schema** vs DB per Tenant | DB per Tenant | ง่ายในการ manage, migration ครั้งเดียว |
| **JWT in sessionStorage** vs httpOnly Cookie | httpOnly Cookie ปลอดภัยกว่า | ง่ายกว่าในการ implement, เหมาะกับ prototype |
| **SQLite for Tests** vs TestContainers | TestContainers ตรงกับ prod มากกว่า | เร็วกว่า, ไม่ต้อง Docker ตอน test |
| **Redis Cache** vs In-memory Cache | In-memory ก็พอสำหรับ single instance | Redis เตรียมไว้สำหรับ scale หลาย instances |
| **RabbitMQ wired but unused** | ไม่ต้องใส่ | เตรียม infrastructure ไว้สำหรับ async tasks ในอนาคต |
| **EF Core Global Query Filter** vs Manual WHERE | Manual WHERE ยืดหยุ่นกว่า | ลดโอกาส data leak, ปลอดภัยกว่า |

---

## 15. คำถามที่อาจถูกถามในสัมภาษณ์

### คำถามเรื่อง Architecture

**Q: ทำไมเลือก Monolith ไม่ใช้ Microservices?**
> A: Project นี้ยังเล็ก ทีมไม่ใหญ่ Monolith ลด complexity ในการพัฒนา, deploy, และ debug ได้มาก เมื่อ project โตขึ้นค่อย migrate ไป Microservices ได้

**Q: ถ้าต้อง scale ระบบนี้ จะทำอย่างไร?**
> A: เริ่มจาก horizontal scaling (เพิ่ม instance ของ API) → Redis เป็น shared cache อยู่แล้วจึงรองรับได้ → ถ้าต้อง scale มากกว่านี้ค่อยแยก service ที่มี load สูงออกไป → ใช้ RabbitMQ ที่เตรียมไว้สำหรับ async communication

**Q: Multi-tenancy มีกี่แบบ ทำไมเลือกแบบนี้?**
> A: มี 3 แบบ (Database per tenant, Schema per tenant, Shared schema) เลือก Shared schema เพราะง่ายที่สุดในการจัดการ ใช้ EF Core Global Query Filter ป้องกัน data leak อัตโนมัติ

### คำถามเรื่อง Security

**Q: JWT ปลอดภัยแค่ไหน? มีจุดอ่อนอะไร?**
> A: JWT ปลอดภัยในเรื่อง integrity (ปลอมแปลงไม่ได้เพราะมี signature) แต่มีข้อจำกัด คือ revoke ไม่ได้ทันที (ต้องรอหมดอายุ) ถ้าต้องการ revoke ได้ ต้องเพิ่ม blacklist ใน Redis

**Q: เก็บ token ใน sessionStorage ปลอดภัยไหม?**
> A: เป็น trade-off ระหว่างความง่ายกับความปลอดภัย sessionStorage เสี่ยงต่อ XSS attack วิธีที่ปลอดภัยกว่าคือใช้ httpOnly cookie ซึ่ง JavaScript อ่านไม่ได้

**Q: ทำไมใช้ PBKDF2 ไม่ใช้ bcrypt?**
> A: ทั้งสองเป็น algorithm ที่ปลอดภัย PBKDF2 เป็น built-in ของ .NET ไม่ต้องพึ่ง library เพิ่ม bcrypt ก็เป็นทางเลือกที่ดี ทั้งคู่ OWASP แนะนำ

### คำถามเรื่อง Database

**Q: ทำไมเลือก PostgreSQL?**
> A: Open-source, performance ดี, ACID compliant, community ใหญ่ รองรับ JSON, full-text search, indexing ที่หลากหลาย

**Q: Global Query Filter คืออะไร?**
> A: เป็น feature ของ EF Core ที่เพิ่ม WHERE clause อัตโนมัติทุกครั้งที่ query ใน project นี้ใช้เพื่อให้ทุก query ของ Patient เพิ่ม `WHERE TenantId = @currentTenantId` โดยอัตโนมัติ ป้องกัน developer ลืมใส่ filter

### คำถามเรื่อง Caching

**Q: Redis cache invalidation ทำยังไง?**
> A: ใช้ write-through invalidation เมื่อสร้างคนไข้ใหม่จะลบ cache key ที่เกี่ยวข้อง (ทั้ง list all และ list by branch) request ถัดไปจะ query จาก DB แล้วเก็บ cache ใหม่

**Q: ถ้า Redis ล่ม ระบบจะทำงานได้ไหม?**
> A: ได้ แต่ช้าลง เพราะทุก request จะ query ตรงไป PostgreSQL แทน (graceful degradation)

### คำถามเรื่อง Testing

**Q: ทำไมเลือก Integration Test ไม่ใช่ Unit Test?**
> A: Integration Test ทดสอบทั้ง pipeline (HTTP → Controller → DB) ได้ครอบคลุมมากกว่า จับ bug ที่เกิดจากการเชื่อมต่อระหว่าง layer ได้ ในขณะที่ Unit Test ทดสอบแค่ function เดียว

**Q: ทำไมใช้ SQLite แทน PostgreSQL ใน test?**
> A: เร็วกว่ามาก ไม่ต้อง setup server รัน test ได้ทันที เหมาะกับ CI/CD แต่ถ้าต้องการความมั่นใจมากขึ้นควรใช้ TestContainers ที่รัน PostgreSQL จริงใน Docker

---

## สรุปสั้นๆ สำหรับท่องก่อนสัมภาษณ์

> **"Clinic POS เป็นระบบจัดการคลินิกแบบ Multi-tenant ใช้ .NET 10 Web API + Next.js 16 สถาปัตยกรรมเป็น Monolith ที่ออกแบบให้ scale ได้ ใช้ JWT สำหรับ authentication, Redis สำหรับ caching, PostgreSQL สำหรับ database, และ EF Core Global Query Filter สำหรับ tenant isolation ทดสอบด้วย Integration Test 4 ตัวที่ครอบคลุม tenant isolation, authentication, authorization, และ data integrity ทั้งหมด deploy ได้ด้วย Docker Compose คำสั่งเดียว"**
