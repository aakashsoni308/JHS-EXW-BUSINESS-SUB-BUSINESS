# Functional Specification: Business/Sub-business Override from ZLOG_EXEC_VAR

**Document ID:** FS-JHS-BUS-OVR-001  
**Version:** 1.0  
**Date:** 24-Mar-2026  
**Object:** Function Module `ZSCM_GET_SHP_DTLS`

---

## 1. Purpose

Enhance `ZSCM_GET_SHP_DTLS` so that `business_id` and `subusiness_id` are derived from configuration table `ZLOG_EXEC_VAR` for specific Shipment Type (`SHTYP`) and Material Group (`MATKL`) combinations.

For matching records, values must be populated from config and the FM `Z_SCM_GET_BUSINESS` must not be called.

---

## 2. Business Requirement

- Parameter Name in `ZLOG_EXEC_VAR`: `JHS_BUSINESS_EXW`
- Match criteria:
  - Shipment Type from header: `ET_HEADER-SHTYP`
  - Material Group from header/items: `ET_HEADER-MATKL` (fallback from corresponding `ET_ITEMS-MATKL` if needed)
- Output mapping:
  - `business_id` <- `ZLOG_EXEC_VAR-REMARKS`
  - `subusiness_id` <- `ZLOG_EXEC_VAR-EWB_UOM_D`

Example maintained entry (as shared):
- `NAME = JHS_BUSINESS_EXW`
- `SHTYP/SHTYPE = TSC1`
- `MATKL/ZZPMATKL1 = EO`
- `ACTIVE = X`
- `REMARKS = RIL01`
- `EWB_UOM_D = PTCS01`

---

## 3. Scope

- In scope:
  - Header-level business assignment logic in `ZSCM_GET_SHP_DTLS`
  - Config read from `ZLOG_EXEC_VAR`
  - Skip `Z_SCM_GET_BUSINESS` call when config match exists
- Out of scope:
  - Changes to `Z_SCM_GET_BUSINESS`
  - Table structure changes in `ZLOG_EXEC_VAR`
  - Upstream shipment creation/update logic

---

## 4. Functional Logic

1. Read active config rows from `ZLOG_EXEC_VAR` for `NAME = 'JHS_BUSINESS_EXW'`.
2. Loop through `ET_HEADER`.
3. Determine effective `MATKL` for the shipment:
   - Use `ET_HEADER-MATKL` first.
   - If initial, derive from matching `ET_ITEMS` by `SHNUMBER`.
4. Match config row by:
   - Header `SHTYP` = config `SHTYP/SHTYPE`
   - Effective `MATKL` = config `MATKL/ZZPMATKL1`
5. On match:
   - Set `business_id` and `subusiness_id` from config.
   - Do not call `Z_SCM_GET_BUSINESS`.
6. If no match:
   - Keep current behavior and call `Z_SCM_GET_BUSINESS`.

---

## 5. Acceptance Criteria

- For matching `SHTYP + MATKL`, output must always come from `ZLOG_EXEC_VAR`.
- For non-matching combinations, existing FM behavior remains unchanged.
- No regression in `ET_HEADER`, `ET_ITEMS`, `ET_DEVICE_DETAILS`.
- No hard-coded business/subbusiness values in ABAP logic.

---

## 6. Test Scenarios

| Test ID | Scenario | Expected Result |
|---|---|---|
| TC-01 | Config exists for `TSC1 + EO` and shipment has same | `business_id=RIL01`, `subusiness_id=PTCS01`, FM skipped |
| TC-02 | Config exists but shipment `SHTYP` differs | FM `Z_SCM_GET_BUSINESS` called |
| TC-03 | Config exists but shipment `MATKL` differs | FM `Z_SCM_GET_BUSINESS` called |
| TC-04 | Header MATKL initial, item MATKL = EO | Match via item MATKL; FM skipped |
| TC-05 | No active config row | Existing FM behavior unchanged |

---

## 7. Risks and Controls

- Risk: Config field naming differences (`SHTYP` vs `SHTYPE`, `MATKL` vs `ZZPMATKL1`).
  - Control: Technical handling supports fallback component resolution.
- Risk: Header MATKL not always filled.
  - Control: Derive MATKL from `ET_ITEMS` using `SHNUMBER`.

