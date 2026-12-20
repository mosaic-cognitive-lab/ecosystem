# Protokol & Kontrak Komunikasi (Host + MCU)

Dokumen ini mendefinisikan batas komunikasi antar-modul dan lintas node untuk [arsitektur TCS × DCS × TAR](ARCHITECTURE.md), diselaraskan dengan spesifikasi normatif `TAR-0` (arsip baseline historis).

> **Penamaan resmi (ADR-010):** Protokol pesan internal dinamai **`TCMP`** (*Tiny Cognitive Message Protocol*) — menghindari tabrakan dengan `TCP` (transport) maupun `CMP`, serta konsisten dengan keluarga akronim `T*` proyek.

## 1. Pemisahan Identitas (ADR-004)

| Dimensi | Tipe di `tar-core` (MCU-friendly) | Arti |
| :--- | :--- | :--- |
| **Agent Identity** | `AgentId(u64)` | Siapa agen pemilik goal & memori persisten. |
| **Module Identity** | `ModuleId(u16)` | Jenis/kapabilitas modul (`TRS`, `TWM`, `TRM`, dll.). |
| **Location / Node** | `NodeId(u16)` | Node tempat instance berada (`ESP32-C3`, `ESP32-S3`, `RPi 5`, `Server`). |

> Menggunakan integer kompak (`u64` / `u16`) di inti `tar-core` menghemat RAM, menghilangkan kebutuhan alokasi string di MCU, dan dapat dipetakan ke URI human-readable (`agent:home`, `node:esp32-s3-desk`) di lapisan Gateway (Profil C).

## 2. Lapisan Wire Format & Transport

| Jalur | Transport | Wire Format | Target |
| :--- | :--- | :--- | :--- |
| **In-process / lokal** | Direct Rust trait / `IPC` | Struct `tar-core` / `postcard` | `TAR-0` / unit test |
| **MCU ↔ Gateway** | **`MQTT`**, UART, atau ESP-NOW | **`TCMP` biner + CRC32** (`tar-wire`; `postcard` opsional) | Profil A (`ESP32-C3`) & B (`ESP32-S3`/`DevKitC`) |
| **Gateway ↔ Server** | `gRPC/HTTP` atau `WebSocket` | `TCMP` biner atau JSON (debugging) | Profil C (`RPi 5`/`PC`) ↔ Profil D |
| **Gateway → Cloud** *(opsional)* | `MQTT` / `HTTPS` | JSON / `postcard` | Sinkronisasi backup & alert |

## 3. Kontrak Inti `tar-core` (`TAR-0` di Rust)

### 3.1 Lifecycle 6 State (Persisten)
`Enabled`, `Disabled`, `Sleeping`, `WaitingForEvent`, `Faulted`, `Archived` (`Ready` & `Running` adalah kondisi runtime sementara, **tidak** pernah disimpan ke flash/disk).

### 3.2 `CommitTurn` (Transaksi Logis Atomik)
Setiap giliran (*turn*) menghasilkan proposal `TurnCommit` yang wajib dicek terhadap `expected_state_revision`:
- `agent_id`, `turn_id`, `definition_revision`, `expected_state_revision`, `new_state_revision`
- `source_event_id` (ditandai `Completed` bersamaan dengan state baru!)
- `next_lifecycle` & `next_state` (`FixedBuf<MAX_PAYLOAD>`)
- `outcome`: `Completed | Yielded | SleepUntil | WaitingForEvent | Failed`
- Opsional: `continuation_event` (untuk `Yielded`), `wake_timer` (untuk `SleepUntil`), `outbox_intents` (untuk tool async/delegasi `TDE`)

Jika `expected_state_revision != current_revision`, store **menolak** dengan `TarError::StaleRevision`.

### 3.3 `Clock` & `PersistentStore` Traits
Inti `tar-core` **tidak** memanggil `std::time`, filesystem, maupun flash secara langsung:
- `Clock`: `now_utc_ms(&self) -> u64` dan `monotonic_ms(&self) -> u64`.
- `PersistentStore<MAX_PAYLOAD>`: `load_agent`, `enqueue_event` (idempoten lewat `idempotency_key`), `next_pending_event`, `list_due_timers`, `materialize_timer`, `commit_turn`.

### 3.4 `ToolRegistry` Statis & `Execution Contract`
- Tanpa refleksi dan tanpa plugin dinamis.
- Tiap tool memiliki `CapabilityId(u16)`, versi, batas ukuran input/output, deadline, dan flag idempotensi.
- Sebelum eksekusi, `tar-core` memverifikasi izin terhadap *allowlist* agen; jika ditolak → `TarError::PermissionDenied`.
- Output tool & LLM diperlakukan sebagai *untrusted data*.
- Kegagalan memakai 13 kelas **`TarError`**: `InvalidInput`, `UnsupportedSchema`, `NotFound`, `CapacityExceeded`, `PermissionDenied`, `Timeout`, `Unavailable`, `StaleRevision`, `SerializationFailure`, `PersistenceFailure`, `BudgetExceeded`, `ToolFailure`, `InternalFault`.

## 4. Amplop Pesan `TCMP` v0.1 (`crates/tar-wire`)

Format wire biner *fixed little-endian header* (`TCMP` magic + versi + header 54 byte + `payload` + `CRC32` IEEE 4 byte) diimplementasikan tanpa heap di [`crates/tar-wire/src/lib.rs`](https://github.com/mosaic-cognitive-lab/tar-runtime/blob/main/crates/tar-wire/src/lib.rs) (repo `tar-runtime`):

```rust
// Representasi logis TCMP v0.1 (header + payload + CRC32 IEEE)
pub struct TcmpEnvelope<'a> {
    pub version: u8,          // 1 = tcmp/0.1
    pub kind: TcmpKind,       // Request | Response | Event | Delegate | Heartbeat
    pub priority: u8,         // 0=low .. 3=critical
    pub message_id: u64,
    pub correlation_id: u64,  // 0 jika pesan root
    pub timestamp_ms: u64,
    pub from_agent: u64,
    pub from_module: u16,
    pub from_node: u16,
    pub to_agent: u64,
    pub to_module: u16,
    pub to_node: u16,         // 0 = routing oleh TCK/TDE
    pub goal_id: u64,         // 0 jika tanpa goal TGM
    pub deadline_ms: u32,
    pub payload_type: u16,
    pub payload: &'a [u8],
}
```

### 4.1 Payload Alert TRS & Kontrak Edge (`crates/tar-edge-c3`)
- Alert `TRS` dikirim sebagai TCMP `Event` dengan `payload_type = 0x0101` (modul 01 TRS, pesan 01 alert) dan payload tetap **12 byte little-endian**: `version=1` (1 B), `reserved=0` (1 B), `sample_cd` (i16), `threshold_cd` (i16), `hysteresis_cd` (i16), `sequence` (u32).
- Frame lengkap **88 byte** = header TCMP 72 + payload 12 + CRC32 4; decoder menolak magic/versi/kind/tipe/CRC/payload yang salah (`EdgeError`).
- Aturan transisi: `Normal -> Alerted` tepat saat `sample >= threshold` (satu alert); `Alerted -> Normal` tepat saat `sample <= threshold - hysteresis`; di dalam band state tetap dan tidak ada alert.
- `EdgeExecutor` (implementasi `PersistentStore`/scheduler `tar-core`) menyimpan state edge di `AgentRecord.state` (format biner `EdgeState`) dan menjadwalkan `SleepUntil { wake_at = now + sleep_after_alert_ms }`; `SleepRequest::new`/`validate_wake_at` menolak `wake_at <= now` dengan `TarError::InvalidInput`.
- `plan_sleep` mengembalikan `DeepSleep { wake_at_utc_ms }` pada deadline pending paling awal, atau `StayAwake` bila ada timer jatuh tempo / tidak ada timer.

## 5. Pola Delegasi & *Fallback* (`TDE`)

```mermaid
sequenceDiagram
    participant Edge as Profil A/B (ESP32)
    participant TDE as TDE (Klien/Gateway)
    participant Srv as Profil C/D (Gateway/Server)

    Edge->>TDE: Event / tugas melebihi kapasitas lokal
    TDE->>Srv: TCMP Delegate (binary+CRC32 + deadline + AgentId)
    alt Respons sebelum deadline
        Srv-->>TDE: TCMP Response (hasil + status)
        TDE-->>Edge: Terapkan hasil via CommitTurn
    else Timeout / Offline / Error
        TDE-->>Edge: Fallback lokal (TRS aturan aman / SleepUntil)
    end
```

## 6. Pertanyaan Terbuka Protokol

1. Skema autentikasi/enkripsi ringan pada `MQTT` lokal (TLS vs PSK/HMAC payload untuk MCU tanpa PSRAM).
2. Strategi negosiasi versi skema antara firmware `TAR-Edge` lama dan `TAR-Server` baru.
