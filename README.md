# Snowflake Secure Data Sharing with Dynamic Data Masking

End-to-end tutorial untuk melakukan **Snowflake Secure Data Sharing** ke account yang berbeda, dengan **Dynamic Data Masking** diterapkan terlebih dahulu agar PII (Personally Identifiable Information) tidak terbaca oleh consumer.

> Provider account: `SFSEAPAC-ARDIYANMUHAMMAD`  
> Consumer account: `AK51133` (`SFSEAPAC.ALVIN_JKT`)

---

## Architecture

![Architecture](architecture.png)

**Alur:**
1. **Source Data** — file CSV/JSON / data mentah masuk ke `PROVIDER_DEMO_DB.RAW`.
2. **Data Preparation** — load via Internal Stage → Customer Table.
3. **Governance & Masking** — pasang **Masking Policy** + **Tag** pada kolom PII (email, phone, NIK, nama). Kontrol via RBAC + Horizon Catalog.
4. **Secure Share** — buat **Secure View** yang membaca tabel ber-mask, lalu di-share ke consumer account melalui `CREATE SHARE`.
5. **Consumer** — consumer account membuat database dari share tersebut. Hanya melihat data yang sudah di-mask.

---

## Prasyarat

- 2 account Snowflake **dalam region & cloud yang sama** (untuk direct share). Beda region → pakai replication / listing.
- Role `ACCOUNTADMIN` di provider untuk create share & masking policy.
- Account locator consumer (contoh: `AK51133`).

---

## Step 1 — Data Preparation (Provider Side)

```sql
USE ROLE ACCOUNTADMIN;

-- 1.1 Buat database & schema
CREATE DATABASE IF NOT EXISTS PROVIDER_DEMO_DB;
CREATE SCHEMA   IF NOT EXISTS PROVIDER_DEMO_DB.SHARED;
USE SCHEMA PROVIDER_DEMO_DB.SHARED;

-- 1.2 Tabel customer dengan kolom PII
CREATE OR REPLACE TABLE CUSTOMERS (
  CUSTOMER_ID NUMBER,
  FULL_NAME   VARCHAR,
  EMAIL       VARCHAR,
  PHONE       VARCHAR,
  NIK         VARCHAR,
  CITY        VARCHAR,
  BALANCE     NUMBER(18,2),
  CREATED_AT  TIMESTAMP_NTZ
);

-- 1.3 Sample data
INSERT INTO CUSTOMERS VALUES
 (1,'Andi Saputra','andi@example.com','08123456789','3201010101010001','Jakarta', 12500000.00, CURRENT_TIMESTAMP()),
 (2,'Budi Santoso','budi@example.com','08129876543','3201010101010002','Bandung',  8500000.00, CURRENT_TIMESTAMP()),
 (3,'Citra Dewi','citra@example.com','08111122334','3201010101010003','Surabaya',22500000.00, CURRENT_TIMESTAMP()),
 (4,'Dewi Lestari','dewi@example.com','08222233445','3201010101010004','Medan',   5500000.00, CURRENT_TIMESTAMP()),
 (5,'Eko Prabowo','eko@example.com','08333344556','3201010101010005','Semarang',17800000.00, CURRENT_TIMESTAMP());

SELECT * FROM CUSTOMERS;
```

> Untuk data dari file (CSV/JSON), gunakan `CREATE STAGE`, `PUT`, lalu `COPY INTO`.

---

## Step 2 — Apply Dynamic Data Masking

Masking policy = function yang dievaluasi **saat query**. Role provider (admin) tetap melihat data asli; role lain (termasuk consumer via share) hanya melihat data ter-mask.

```sql
-- 2.1 Masking policies
CREATE OR REPLACE MASKING POLICY mask_email AS (val STRING) RETURNS STRING ->
  CASE WHEN CURRENT_ROLE() IN ('ACCOUNTADMIN','PROVIDER_PII_ROLE') THEN val
       ELSE REGEXP_REPLACE(val,'.+@','****@') END;

CREATE OR REPLACE MASKING POLICY mask_phone AS (val STRING) RETURNS STRING ->
  CASE WHEN CURRENT_ROLE() IN ('ACCOUNTADMIN','PROVIDER_PII_ROLE') THEN val
       ELSE CONCAT(LEFT(val,4),'******') END;

CREATE OR REPLACE MASKING POLICY mask_nik AS (val STRING) RETURNS STRING ->
  CASE WHEN CURRENT_ROLE() IN ('ACCOUNTADMIN','PROVIDER_PII_ROLE') THEN val
       ELSE SHA2(val) END;     -- one-way hash

CREATE OR REPLACE MASKING POLICY mask_name AS (val STRING) RETURNS STRING ->
  CASE WHEN CURRENT_ROLE() IN ('ACCOUNTADMIN','PROVIDER_PII_ROLE') THEN val
       ELSE CONCAT(LEFT(val,1),'***') END;

-- 2.2 Attach policies ke kolom
ALTER TABLE CUSTOMERS MODIFY COLUMN EMAIL     SET MASKING POLICY mask_email;
ALTER TABLE CUSTOMERS MODIFY COLUMN PHONE     SET MASKING POLICY mask_phone;
ALTER TABLE CUSTOMERS MODIFY COLUMN NIK       SET MASKING POLICY mask_nik;
ALTER TABLE CUSTOMERS MODIFY COLUMN FULL_NAME SET MASKING POLICY mask_name;
```

**Hasil** untuk role non-admin / consumer:

| FULL_NAME | EMAIL              | PHONE       | NIK (hashed)              |
|-----------|--------------------|-------------|---------------------------|
| A***      | ****@example.com   | 0812******  | a1b2c3...                 |

---

## Step 3 — Create Secure View & Outbound Share

```sql
-- 3.1 Secure View (best practice — jangan share table langsung)
CREATE OR REPLACE SECURE VIEW V_CUSTOMERS_SHARED AS
  SELECT CUSTOMER_ID, FULL_NAME, EMAIL, PHONE, NIK, CITY, BALANCE, CREATED_AT
  FROM CUSTOMERS;

-- 3.2 Buat share
CREATE SHARE IF NOT EXISTS CUSTOMERS_MASKED_SHARE
  COMMENT='Masked customers data shared to consumer account';

-- 3.3 Grant privileges ke share
GRANT USAGE ON DATABASE PROVIDER_DEMO_DB                       TO SHARE CUSTOMERS_MASKED_SHARE;
GRANT USAGE ON SCHEMA   PROVIDER_DEMO_DB.SHARED                TO SHARE CUSTOMERS_MASKED_SHARE;
GRANT SELECT ON VIEW    PROVIDER_DEMO_DB.SHARED.V_CUSTOMERS_SHARED TO SHARE CUSTOMERS_MASKED_SHARE;

-- 3.4 Tambahkan consumer account
ALTER SHARE CUSTOMERS_MASKED_SHARE ADD ACCOUNTS = AK51133;

-- 3.5 Verifikasi
SHOW SHARES LIKE 'CUSTOMERS_MASKED_SHARE';
DESC SHARE CUSTOMERS_MASKED_SHARE;
```

---

## Step 4 — Consume the Share (Consumer Side)

Login ke account consumer (`AK51133`):

```sql
USE ROLE ACCOUNTADMIN;

-- 4.1 Lihat inbound share
SHOW SHARES;

-- 4.2 Mount share menjadi database
CREATE DATABASE CUSTOMERS_FROM_PROVIDER
  FROM SHARE <provider_org>.<provider_account>.CUSTOMERS_MASKED_SHARE;
-- contoh: SFSEAPAC.ARDIYANMUHAMMAD.CUSTOMERS_MASKED_SHARE

-- 4.3 Grant ke role lain
GRANT IMPORTED PRIVILEGES ON DATABASE CUSTOMERS_FROM_PROVIDER TO ROLE ANALYST;

-- 4.4 Query — semua PII sudah ter-mask
SELECT * FROM CUSTOMERS_FROM_PROVIDER.SHARED.V_CUSTOMERS_SHARED;
```

---

## Step 5 — Validation

Provider (ACCOUNTADMIN) — data asli:
```sql
SELECT FULL_NAME, EMAIL, PHONE, NIK FROM PROVIDER_DEMO_DB.SHARED.CUSTOMERS;
-- Andi Saputra | andi@example.com | 08123456789 | 3201010101010001
```

Consumer (any role) — data ter-mask:
```sql
SELECT FULL_NAME, EMAIL, PHONE, NIK FROM CUSTOMERS_FROM_PROVIDER.SHARED.V_CUSTOMERS_SHARED;
-- A***         | ****@example.com | 0812******   | <sha256 hash>
```

---

## Cleanup (opsional)

```sql
-- Provider
DROP SHARE  CUSTOMERS_MASKED_SHARE;
DROP DATABASE PROVIDER_DEMO_DB;

-- Consumer
DROP DATABASE CUSTOMERS_FROM_PROVIDER;
```

---

## Best Practices

- **Selalu share via Secure View / Secure UDF**, jangan share table mentah.
- **Pakai Tag-Based Masking** (`CREATE TAG PII; ALTER TAG PII SET MASKING POLICY ...`) untuk skala besar.
- **Hash one-way (SHA2)** untuk identifier yang tetap perlu di-join consumer side tanpa expose nilai asli.
- **Role hierarchy**: hanya role tertentu (e.g., `PROVIDER_PII_ROLE`) yang boleh lihat data asli.
- **Audit**: `SNOWFLAKE.ACCOUNT_USAGE.POLICY_REFERENCES` & `ACCESS_HISTORY` untuk lacak siapa query apa.
- **Cross-region / cross-cloud**: pakai **Secure Data Sharing via Listing** (Marketplace privata) atau **Account Replication**.

---

## File di Repository ini

| File                  | Deskripsi                                  |
|-----------------------|--------------------------------------------|
| `README.md`           | Tutorial ini                                |
| `architecture.png`    | Diagram arsitektur (icon resmi Snowflake)   |
| `diagram_spec.yaml`   | Spec YAML untuk re-render diagram           |
| `sql/01_provider_setup.sql`     | DDL provider (DB, table, sample data) |
| `sql/02_masking_policies.sql`   | Masking policies & attach           |
| `sql/03_create_share.sql`       | Secure view + outbound share        |
| `sql/04_consumer_setup.sql`     | Consumer side mount share           |

---

Powered by Snowflake AI Data Cloud.
