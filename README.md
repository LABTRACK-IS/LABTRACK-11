# Laboratory Notebook - Entry 11

**Notebook ID:** `LAB-NB-20261130-011`
**Experiment date:** 2026-11-30
**Principal Investigator:** Automated Lab System
**Experiment:** LabTrack iteration 11 - continuation study

---

## Abstract

This entry records the current state of the LabTrack specimen collection at iteration 11. The notebook continues the longitudinal study begun in earlier iterations, documenting the apparatus, reagents, and observed behaviors.

The collection now spans eleven experimental passes. This entry stabilizes the observation record for future reference and comparative analysis.

## Backend specimens

| Specimen class | Recorded count |
|----------------|----------------|
| Controllers | 29 |
| Application services | 17 |
| Domain entities | 32 |
| Schema migrations | 10 |
| Test cultures | 23 |
| C# specimens | 350 |
| Unresolved observations (TODO) | 0 |

### Controller specimens (29)

- AiAssistant
- Analytics
- Asset
- Audit
- Auth
- ChainOfCustody
- Communication
- Financial
- IdempotencyRecords
- InstructorCommunication
- Laboratories
- Maintenance
- MaintenanceRecord
- MaintenanceRecords
- Network
- NetworkIncident
- NetworkInfo
- Notification
- PcUsage
- ProblemReport
- Qr
- QrAdmin
- QrSession
- RepairTicket
- Replacement
- ReplacementRecord
- Reservation
- Users
- Workstations

### Service specimens (17)

- AiAssistant
- Analytics
- Asset
- Audit
- Auth
- Communication
- Financial
- Maintenance
- Network
- Notification
- PcUsage
- ProblemReport
- Qr
- RepairTicket
- Replacement
- Reservation
- User

### Entity specimens (32)

- AiChatMessage
- AiChatSession
- Asset
- AuditLog
- AuthSession
- ChainOfCustodyEvent
- Communication
- ComponentReplacement
- DamageAttribution
- FinancialExpense
- FinancialRecord
- IdempotencyKey
- InstructorCommunication
- Laboratory
- MaintenanceRecord
- MaintenanceSchedule
- NetworkDevice
- NetworkIncident
- Notification
- PcTelemetryEvent
- PcUsageLog
- ProblemReport
- QrCode
- QrSession
- RefreshToken
- RepairTicket
- ReplacementRecord
- ReplacementRequest
- Reservation
- User
- Workstation
- WorkstationSession

### Migration lineage (10)

- 20261024094702_FixShadowColumns
- 20261024094702_FixShadowColumns.Designer
- 20261024162809_AddNetworkDevices
- 20261024162809_AddNetworkDevices.Designer
- 20261024165714_AddPcUsageLogBaseEntityColumns
- 20261024165714_AddPcUsageLogBaseEntityColumns.Designer
- 20261024172815_DropShadowFkColumns-20261025012745
- 20261024172815_DropShadowFkColumns-20261025012745.Designer
- 20261025055855_AddReplacementRecordAndInstructorCommTables
- 20261025055855_AddReplacementRecordAndInstructorCommTables.Designer

## Frontend specimens

| Specimen class | Recorded count |
|----------------|----------------|
| Admin view cultures | 0 |
| Instructor view cultures | 0 |
| Route page specimens | 30 |
| Custom hook specimens | 3 |
| TS/TSX specimens | 50 |
| Test cultures | 0 |
| Unresolved observations (TODO) | 0 |

### Admin view cultures (0)


### Instructor view cultures (0)


### Hook specimens (3)

- useNotificationPolling
- usePcSession
- useRealtime

## Open observations

All unresolved observations are filed in the issue log with tags: `backend`, `frontend`, `security`, `testing`, `quality`, `docs`.

## Protocols

### Backend activation protocol

    cd backend/LabTrack.CSharp/src/LabTrack.Api
    dotnet restore
    dotnet run

### Frontend activation protocol

    cd frontend
    npm install
    npm run dev

### Observation endpoints

- Frontend : http://localhost:3000
- Swagger  : http://localhost:5000/swagger
- Health   : http://localhost:5000/health/live

---

Notebook entry filed 2026-11-30 05:10:38
Entry reference: `LAB-NB-20261130-011`
