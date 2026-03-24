# Technical Specification: Config Driven Business/Sub-business Mapping

**Document ID:** TS-JHS-BUS-OVR-001  
**Version:** 1.0  
**Date:** 24-Mar-2026  
**Object:** `ZSCM_GET_SHP_DTLS` (Function Module)  
**Reference FS:** `FS-ZSCM_GET_SHP_DTLS-Business-Override.md`

---

## 1. Technical Objective

Implement a pre-check in final header enrichment loop to assign `business_id` and `subusiness_id` from `ZLOG_EXEC_VAR` for matching `SHTYP + MATKL`, and bypass `Z_SCM_GET_BUSINESS` for matched cases.

---

## 2. ABAP Guideline Compliance

- NetWeaver 7.31 compatible syntax only.
- No inline declarations, no constructor operators, no table expressions.
- No `SELECT *`; select only required fields.
- `SY-SUBRC` checked after `SELECT`, `READ TABLE`, `CALL FUNCTION`.
- No hard-coded business values.
- Use readable local naming (`lv_`, `lt_`, `lw_`, `lc_`, `<lfs_`).
- Cursor markers around generated block:
  - `" BEGIN: Cursor Generated Code`
  - `" END: Cursor Generated Code`

---

## 3. Data Model and Mapping

### 3.1 Configuration Source

Table: `ZLOG_EXEC_VAR`  
Filter:
- `MANDT = SY-MANDT`
- `NAME  = 'JHS_BUSINESS_EXW'`
- `ACTIVE = 'X'`

Consumed fields:
- `NAME`
- `ACTIVE`
- `SHTYP` (or equivalent header field in table)
- `MATKL` (or equivalent material group field in table)
- `REMARKS` (business_id)
- `EWB_UOM_D` (subusiness_id)

### 3.2 Output Target

`ET_HEADER` line:
- `BUSINESS_ID`
- `SUBUSINESS_ID`
- (retain existing `SUBFORMAT_CODE` behavior for FM-driven path)

---

## 4. Change Points

1. Add constant:
   - `lc_business_exw TYPE zlog_exec_var-name VALUE 'JHS_BUSINESS_EXW'`
2. Add local type/table for config rows matching selected fields only.
3. Load config once before output header business loop.
4. In final `LOOP AT et_header ASSIGNING <ls_header>`:
   - Derive effective MATKL (header first, then item fallback by shnumber).
   - Find matching config row using `SHTYP` and MATKL.
   - If found:
     - set `business_id = remarks`
     - set `subusiness_id = ewb_uom_d`
     - skip `Z_SCM_GET_BUSINESS`.
   - Else:
     - keep existing FM call path.

---

## 5. Pseudocode

```abap
SELECT name active shtyp matkl remarks ewb_uom_d
  FROM zlog_exec_var
  INTO TABLE lt_cfg_bus
  WHERE mandt = sy-mandt
    AND name = lc_business_exw
    AND active = 'X'.
IF sy-subrc = 0.
  SORT lt_cfg_bus BY shtyp matkl.
ENDIF.

LOOP AT et_header ASSIGNING <ls_header>.
  lv_header_matkl = <ls_header>-matkl.
  IF lv_header_matkl IS INITIAL.
    READ TABLE et_items INTO lw_item_bus
      WITH KEY shnumber = <ls_header>-shnumber BINARY SEARCH.
    IF sy-subrc = 0.
      lv_header_matkl = lw_item_bus-matkl.
    ENDIF.
  ENDIF.

  READ TABLE lt_cfg_bus INTO lw_cfg_bus
    WITH KEY shtyp = <ls_header>-shtyp
             matkl = lv_header_matkl
    BINARY SEARCH.
  IF sy-subrc = 0.
    <ls_header>-business_id = lw_cfg_bus-remarks.
    <ls_header>-subusiness_id = lw_cfg_bus-ewb_uom_d.
    CONTINUE.
  ENDIF.

  " existing Z_SCM_GET_BUSINESS call
ENDLOOP.
```

---

## 6. Error and Fallback Handling

- If no config found or no row match: use existing FM logic.
- If MATKL cannot be derived: use existing FM logic.
- No new exception raised; follows existing non-breaking pattern.

---

## 7. Performance Considerations

- One-time config read outside loop.
- Lookup table sorted by `SHTYP MATKL`, read by `BINARY SEARCH`.
- Avoids unnecessary FM calls for configured combinations.

---

## 8. Unit Test Matrix

| Test | Input | Config | Expected |
|---|---|---|---|
| UT-01 | `SHTYP=TSC1`, `MATKL=EO` | Active row exists | IDs from config, FM not called |
| UT-02 | `SHTYP=TSC1`, `MATKL=XX` | Row only for EO | FM called |
| UT-03 | `SHTYP=ABC1`, `MATKL=EO` | Row only for TSC1 | FM called |
| UT-04 | Header MATKL initial, item MATKL EO | Row exists | IDs from config |
| UT-05 | Config inactive | none active | FM called |

