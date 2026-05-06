# FlexRIC xApp Changes — Call Flow & Communication Reference

## Overview

This document describes the call flow, xApp requirements, and E2 communication patterns across the modified files in this branch. All changes touch four xApp components and one configuration/build file.

---

## Modified Files

| File | Category | Summary |
|------|----------|---------|
| `examples/xApp/c/kpm_rc/xapp_kpm_rc.c` | xApp | Added RC Style 2 PRB control, S-NSSAI octet-string filter, `find_sm_idx_safe`, node-type guard |
| `examples/xApp/c/monitor/xapp_kpm_moni.c` | xApp | S-NSSAI filter upgraded to full octet-string, code style cleanup |
| `examples/xApp/c/monitor/xapp_rc_moni.c` | xApp | ASN.1 field access fix (`->` not `.`), CBOR codec source list add |
| `examples/xApp/c/monitor/RRC_MESSAGES/CMakeLists.txt` | Build | Added `-gen-CBOR` to asn1c options |
| `examples/xApp/c/monitor/RRC_MESSAGES/nr-rrc-17.3.0.cmake` | Build | Added 18 CBOR codec source files |
| `flexric.conf` | Config | `NEAR_RIC_IP` changed from `127.0.0.1` → `10.10.10.123` |
| `src/xApp/db/sqlite3/sqlite3_wrapper.c` | DB | Code style normalisation only (no logic change) |

---

## Architecture: xApp ↔ Near-RIC ↔ E2 Node

```
┌────────────────────────────────────────────────────────────────┐
│  xApp Process (one of: xapp_kpm_rc, xapp_kpm_moni, xapp_rc_moni)  │
│                                                                │
│  init_xapp_api()  ──────────────────────────────────────────┐ │
│  e2_nodes_xapp_api()                                        │ │
│  report_sm_xapp_api() / control_sm_xapp_api()               │ │
│  rm_report_sm_xapp_api()                                    │ │
│  try_stop_xapp_api()                                        │ │
└─────────────────────────────────────────────────┬───────────┘ │
                                                  │ E42 interface
                                                  ▼
                                        ┌──────────────────┐
                                        │  Near-RIC         │
                                        │  IP: 10.10.10.123 │
                                        └────────┬─────────┘
                                                 │ E2AP (SCTP)
                                                 ▼
                                        ┌──────────────────┐
                                        │  E2 Node (gNB/DU)│
                                        │  SM: KPM id=2    │
                                        │  SM: RC  id=3    │
                                        └──────────────────┘
```

---

## xApp: `xapp_kpm_rc`

**Path:** [`examples/xApp/c/kpm_rc/xapp_kpm_rc.c`](../examples/xApp/c/kpm_rc/xapp_kpm_rc.c)

This xApp performs combined KPM monitoring and RC control in two sequential phases, separated by `xapp_wait_end_api()`.

### Requirements

- Near-RIC reachable at `NEAR_RIC_IP` (set in `flexric.conf`)
- At least one E2 node connected advertising both KPM (RAN function id=2) and RC (RAN function id=3)
- KPM measurement unit file accessible at `KPM_MEAS_LIST` path (loaded into hash table at startup)
- pthread mutex support (for UE ID shared state)
- RC control target node must be `ngran_gNB_DU` or `ngran_gNB` type

### Global State

```c
// examples/xApp/c/kpm_rc/xapp_kpm_rc.c:19-25
static ue_id_e2sm_t ue_id;          // shared UE ID updated from KPM callbacks
static uint64_t const period_ms = 1000; // KPM granularity period
static pthread_mutex_t mtx;         // guards ue_id across callback/main threads
static assoc_ht_open_t ht = {0};    // hash table: measurement name → unit string
```

### Startup & Init Phase

```c
// examples/xApp/c/kpm_rc/xapp_kpm_rc.c:721-741
int main(int argc, char *argv[])
{
  fr_args_t args = init_fr_args(argc, argv);   // parse CLI args (config path etc.)
  init_xapp_api(&args);                         // connect to Near-RIC
  sleep(1);                                     // wait for E2 node list to populate

  init_kpm_meas_unit_hash_table();              // load KPM_MEAS_LIST into ht
  e2_node_arr_xapp_t nodes = e2_nodes_xapp_api(); // fetch connected E2 nodes
  assert(nodes.len > 0);

  pthread_mutexattr_t attr = {0};
  pthread_mutex_init(&mtx, &attr);

  sm_ans_xapp_t **hndl = calloc(nodes.len, sizeof(sm_ans_xapp_t *));
```

### Hash Table: Measurement Name → Unit

```c
// examples/xApp/c/kpm_rc/xapp_kpm_rc.c:54-73
static void init_kpm_meas_unit_hash_table(void)
{
  FILE *fp = fopen(KPM_MEAS_LIST, "r");        // open measurement list file
  assoc_ht_open_init(&ht, sizeof(char *), cmp_str, free_str, hash_func);
  char line[128];
  while (fgets(line, sizeof(line), fp))
  {
    char *col1, *col2;
    sscanf(line, "%ms %ms", &col1, &col2);     // col1=name, col2=unit
    assoc_ht_open_insert(&ht, &col1, sizeof(char *), col2);
  }
  fclose(fp);
}
```

Hash key: `char *` (measurement name). Hash fn: Murmur3-32 with seed=42.

### Phase 1: KPM SUBSCRIPTION

```
main()
  └─ for each E2 node:
       find_sm_idx(n->rf, n->len_rf, eq_sm, KPM_ran_function=2)
       for each report style in KPM RAN function def:
         gen_kpm_subs(ran_func, report_item)
           └─ fills kpm_sub_data_t:
                event trigger (period_ms=1000)
                action definition (format depends on style)
                  fill_report_style_1() → FORMAT_1_ACTION_DEFINITION
                  fill_report_style_4() → FORMAT_4_ACTION_DEFINITION (S-NSSAI filter)
         report_sm_xapp_api(&n->id, KPM_ran_function=2, &kpm_sub, sm_cb_kpm)
           → sends RIC SUBSCRIPTION REQUEST to Near-RIC
           → returns sm_ans_xapp_t handle
```

#### KPM Action Definition: Style 1

```c
// examples/xApp/c/kpm_rc/xapp_kpm_rc.c:593-650
// FORMAT_1_ACTION_DEFINITION
// Iterates all measurements from RAN function def.
// Special case: CARR.PDSCHMCSDist → 8×3×32=768 distribution bin labels (RI × MCS table × MCS value)
// All other measurements → single noLabel entry
```

#### KPM Action Definition: Style 4 (S-NSSAI Filter) — CHANGED

```c
// examples/xApp/c/kpm_rc/xapp_kpm_rc.c:535-572
// OLD: filter_predicate(S_NSSAI_TEST_COND_TYPE, EQUAL_TEST_COND, 1)
//      → simple 1-byte octet string value = 0x01

// NEW: full 4-byte S-NSSAI encoding
uint8_t snssai_bytes[4] = {0x01, 0x01, 0x02, 0x03}; // SST=1, SD=010203

test_info_lst_t snssai_cond = {0};
snssai_cond.test_cond_type = S_NSSAI_TEST_COND_TYPE;
snssai_cond.test_cond = calloc(1, sizeof(test_cond_e));
*snssai_cond.test_cond = EQUAL_TEST_COND;
snssai_cond.test_cond_value = calloc(1, sizeof(test_cond_value_t));
snssai_cond.test_cond_value->type = OCTET_STRING_TEST_COND_VALUE;
snssai_cond.test_cond_value->octet_string_value = calloc(1, sizeof(byte_array_t));
snssai_cond.test_cond_value->octet_string_value->len = sizeof(snssai_bytes);  // 4 bytes
snssai_cond.test_cond_value->octet_string_value->buf = calloc(sizeof(snssai_bytes), 1);
memcpy(snssai_cond.test_cond_value->octet_string_value->buf, snssai_bytes, sizeof(snssai_bytes));
```

This change encodes the full S-NSSAI (SST + SD) in the matching condition rather than just the SST integer. Required for E2 nodes that validate the complete S-NSSAI structure.

### KPM Indication Callback

```c
// examples/xApp/c/kpm_rc/xapp_kpm_rc.c:264-300
static void sm_cb_kpm(sm_ag_if_rd_t const *rd)
{
  // Called by xApp framework when E2 node sends RIC INDICATION
  assert(rd->type == INDICATION_MSG_AGENT_IF_ANS_V0);
  assert(rd->ind.type == KPM_STATS_V3_0);

  kpm_ind_data_t const *ind = &rd->ind.kpm.ind;
  kpm_ric_ind_hdr_format_1_t const *hdr_frm_1 = &ind->hdr.kpm_ric_ind_hdr_format_1;

  int64_t const now = time_now_us();
  // Latency measurement: now - hdr_frm_1->collectStartTime  [μs]

  if (ind->msg.type == FORMAT_1_INDICATION_MESSAGE)
    log_kpm_measurements(&ind->msg.frm_1);
  else if (ind->msg.type == FORMAT_3_INDICATION_MESSAGE)
    log_kpm_ind_msg_frm_3(&ind->msg.frm_3);
}
```

**KPM Format 1 — per-cell measurements:**

```c
// examples/xApp/c/kpm_rc/xapp_kpm_rc.c:223-246
// Nested loops: meas_data_lst[j] × meas_info_lst[i] × label_info_lst[z]
// Dispatches to:
//   log_int_value()   → integer measurement (noLabel or distBin)
//   log_real_value()  → real measurement
// Unit looked up via get_meas_unit(name_str) → ht
```

**KPM Format 3 — per-UE measurements:**

```c
// examples/xApp/c/kpm_rc/xapp_kpm_rc.c:249-261
// Iterates ue_meas_report_lst_len entries
// Logs UE ID via dispatch table log_ue_id_e2sm[type]:
//   log_gnb_ue_id()   → gNB-mono / CU / CU-CP
//   log_du_ue_id()    → gNB-DU
//   log_cuup_ue_id()  → gNB-CU-UP
// Then logs measurements via log_kpm_measurements()
```

### Phase Transition: `xapp_wait_end_api()`

```
// examples/xApp/c/kpm_rc/xapp_kpm_rc.c:775
// Blocks until KPM subscription phase completes (user signal or timeout)
// OLD: sleep(5)  — fixed 5-second delay
// NEW: xapp_wait_end_api() — event-driven, cleaner lifecycle
```

This is a significant behavioural change: the xApp now waits for the KPM subscription reporting phase to naturally conclude rather than forcing a fixed 5-second gap before issuing RC control.

### Phase 2: RC CONTROL — CHANGED

```c
// examples/xApp/c/kpm_rc/xapp_kpm_rc.c:779-808
int const RC_ran_function = 3;

for (size_t i = 0; i < nodes.len; ++i)
{
  e2_node_connected_xapp_t *n = &nodes.n[i];

  // GUARD: only target DU or mono-gNB nodes (CU-CP/CU-UP skipped)
  if (n->id.type != ngran_gNB_DU && n->id.type != ngran_gNB)
    continue;

  // SAFE LOOKUP: does not assert-crash if RC SM not found
  size_t idx;
  if (!find_sm_idx_safe(n->rf, n->len_rf, RC_ran_function, &idx))
  {
    printf("[KPM RC]: DU node has no RC SM, skipping\n");
    continue;
  }

  if (n->rf[idx].defn.rc.ctrl != NULL)
  {
    // NEW: RC Control Style 2 — PRB reservation
    rc_ctrl_req_data_t rc_ctrl_prb = gen_rc_ctrl_style2_msg(5, 50);
    control_sm_xapp_api(&n->id, RC_ran_function, &rc_ctrl_prb);
    free_rc_ctrl_req_data(&rc_ctrl_prb);
    // OLD: gen_rc_ctrl_msg() → Style 1 QoS flow mapping only
  }
}
```

#### RC Control Style 2: PRB Allocation — NEW

```c
// examples/xApp/c/kpm_rc/xapp_kpm_rc.c:418-452
static rc_ctrl_req_data_t gen_rc_ctrl_style2_msg(uint32_t min_prb, uint32_t max_prb)
{
  rc_ctrl_req_data_t rc_ctrl = {0};

  // HEADER
  rc_ctrl.hdr.format = FORMAT_1_E2SM_RC_CTRL_HDR;
  rc_ctrl.hdr.frmt_1.ric_style_type = 2;           // E2SM-RC Control Style 2
  rc_ctrl.hdr.frmt_1.ue_id = cp_ue_id_e2sm(&ue_id); // UE ID from KPM callback (mutex)
  rc_ctrl.hdr.frmt_1.ctrl_act_id = PRB_allocation_7_6_5_1; // Action ID = 6

  // MESSAGE
  rc_ctrl.msg.format = FORMAT_1_E2SM_RC_CTRL_MSG;
  rc_ctrl.msg.frmt_1.sz_ran_param = 2;

  // RAN Param [0]: MIN_PRB_ALLOC (id=1) = min_prb (default: 5)
  // RAN Param [1]: MAX_PRB_ALLOC (id=2) = max_prb (default: 50)
  // Both: ELEMENT_KEY_FLAG_FALSE_RAN_PARAMETER_VAL_TYPE / INTEGER_RAN_PARAMETER_VALUE
}
```

New enumerations added:

```c
// examples/xApp/c/kpm_rc/xapp_kpm_rc.c:314-323
typedef enum { PRB_allocation_7_6_5_1 = 6 } rc_ctrl_service_style_2_e;
typedef enum { MIN_PRB_ALLOC_8_4_5_2 = 1, MAX_PRB_ALLOC_8_4_5_2 = 2 } prb_alloc_param_e;
```

The `7_6_5_1` / `8_4_5_2` suffixes reference O-RAN WG3 E2SM-RC specification section numbers.

#### Safe SM Index Lookup — NEW

```c
// examples/xApp/c/kpm_rc/xapp_kpm_rc.c:708-719
static bool find_sm_idx_safe(sm_ran_function_t *rf, size_t sz, int const id, size_t *out_idx)
{
  for (size_t i = 0; i < sz; i++)
  {
    if (rf[i].id == id)
    {
      *out_idx = i;
      return true;
    }
  }
  return false;  // caller decides: skip or abort
}
```

Contrasts with existing `find_sm_idx()` which calls `assert(0 != 0)` on miss — crashing the process. `find_sm_idx_safe` allows graceful handling when a DU node has no RC SM.

### Teardown Phase

```c
// examples/xApp/c/kpm_rc/xapp_kpm_rc.c:810-837
xapp_wait_end_api();   // wait for RC control phase

// Unsubscribe all KPM subscriptions
for (int i = 0; i < nodes.len; ++i) {
  for (size_t j = 0; j < n->rf[idx].defn.kpm.sz_ric_report_style_list; j++)
    if (hndl[i][j].success == true)
      rm_report_sm_xapp_api(hndl[i][j].u.handle);
  free(hndl[i]);
}
free(hndl);

free_kpm_meas_unit_hash_table();   // free ht
while (try_stop_xapp_api() == false) usleep(1000);
free_e2_node_arr_xapp(&nodes);
pthread_mutex_destroy(&mtx);
```

### Complete `xapp_kpm_rc` Call Flow

```
main()
  init_fr_args()
  init_xapp_api()           ─── connect to Near-RIC (10.10.10.123)
  sleep(1)
  init_kpm_meas_unit_hash_table()
  e2_nodes_xapp_api()       ─── query connected E2 nodes list
  pthread_mutex_init()
  calloc(hndl)

  [KPM PHASE]
  for each node:
    find_sm_idx(KPM_id=2)   ─── locate KPM SM in node's RF list
    for each report style:
      gen_kpm_subs()
        gen event trigger    ─── period_ms=1000
        fill_report_style_1() or fill_report_style_4()
      report_sm_xapp_api()  ─── send RIC SUBSCRIPTION REQUEST
        ← sm_cb_kpm()       ─── called per indication (async, locked)
            log_kpm_measurements() or log_kpm_ind_msg_frm_3()

  xapp_wait_end_api()       ─── event-driven phase boundary (was: sleep(5))

  [RC PHASE]
  for each node:
    guard: ngran_gNB_DU or ngran_gNB only
    find_sm_idx_safe(RC_id=3) ─── safe: skip if absent
    gen_rc_ctrl_style2_msg(min_prb=5, max_prb=50)
    control_sm_xapp_api()   ─── send RIC CONTROL REQUEST (Style 2: PRB reservation)
    free_rc_ctrl_req_data()

  xapp_wait_end_api()

  [TEARDOWN]
  rm_report_sm_xapp_api()   ─── unsubscribe each KPM handle
  free_kpm_meas_unit_hash_table()
  try_stop_xapp_api()
  free_e2_node_arr_xapp()
  pthread_mutex_destroy()
```

---

## xApp: `xapp_kpm_moni`

**Path:** [`examples/xApp/c/monitor/xapp_kpm_moni.c`](../examples/xApp/c/monitor/xapp_kpm_moni.c)

Pure KPM monitoring xApp. Subscribes to all KPM report styles for all E2 nodes. No RC control. Changes in this diff are:

1. Identical S-NSSAI filter upgrade as in `xapp_kpm_rc` (`fill_report_style_4`)
2. Code style normalisation (pointer style, brace placement)

### Requirements

- Near-RIC reachable
- KPM SM (id=2) supported by E2 nodes
- `KPM_MEAS_LIST` file readable

### Call Flow

```
main()
  init_fr_args()
  init_xapp_api()
  sleep(1)
  init_kpm_meas_unit_hash_table()
  e2_nodes_xapp_api()
  pthread_mutex_init()
  calloc(hndl)

  for each node:
    find_sm_idx(KPM_id=2)
    for each report style:
      gen_kpm_subs()
      report_sm_xapp_api(&n->id, 2, &kpm_sub, sm_cb_kpm)
        ← sm_cb_kpm()   [async]
            FORMAT_1 → log_kpm_measurements()
            FORMAT_3 → log_kpm_ind_msg_frm_3()

  xapp_wait_end_api()

  for each node:
    for each handle:
      rm_report_sm_xapp_api()
  free_kpm_meas_unit_hash_table()
  try_stop_xapp_api()
  free_e2_node_arr_xapp()
  pthread_mutex_destroy()
```

### S-NSSAI Filter Change (same as `xapp_kpm_rc`)

```c
// examples/xApp/c/monitor/xapp_kpm_moni.c (fill_report_style_4)
// OLD: filter_predicate(S_NSSAI_TEST_COND_TYPE, EQUAL_TEST_COND, 1)  // 1-byte value=1
// NEW: 4-byte S-NSSAI {0x01, 0x01, 0x02, 0x03} (SST=1, SD=010203)
//      direct struct construction (no filter_predicate helper)
```

---

## xApp: `xapp_rc_moni`

**Path:** [`examples/xApp/c/monitor/xapp_rc_moni.c`](../examples/xApp/c/monitor/xapp_rc_moni.c)

RC REPORT monitoring xApp. Subscribes to RC REPORT service styles, decodes RRC messages (DL/UL DCCH) from RC indications, and logs UE ID / RRC state changes.

### Requirements

- Near-RIC reachable
- RC SM (id=3) supported by E2 nodes
- NR RRC ASN.1 codec compiled (DL-DCCH-Message, UL-DCCH-Message, CellGroupConfig)
- CBOR codec now also compiled (new in this diff)

### Critical Bug Fix: ASN.1 Field Access

```c
// examples/xApp/c/monitor/xapp_rc_moni.c (log_meas_report)
// OLD (WRONG):
for (int i = 0; i < results->measResultServingMOList.list.count; i++) {
  NR_MeasResultServMO_t *measresultservmo = results->measResultServingMOList.list.array[i];

// NEW (CORRECT):
for (int i = 0; i < results->measResultServingMOList->list.count; i++) {
  NR_MeasResultServMO_t *measresultservmo = results->measResultServingMOList->list.array[i];
```

`measResultServingMOList` is a pointer in the ASN.1 generated struct (OPTIONAL field), so must be accessed via `->` not `.`. Same fix applied to DL-DCCH message parsing:

```c
// examples/xApp/c/monitor/xapp_rc_moni.c (log_octet_str_ran_param_value)
// OLD: msg->message.present / msg->message.choice.c1->...
// NEW: msg->message->present / msg->message->choice.c1->...
// (NR_DL_DCCH_MessageType is a CHOICE pointer in ASN.1 gen output)
```

### Indication Callback: `sm_cb_rc`

```c
// examples/xApp/c/monitor/xapp_rc_moni.c:356-381
static void sm_cb_rc(sm_ag_if_rd_t const *rd)
{
  // FORMAT_1_HDR + FORMAT_1_MSG → log_ind_1_1()
  //   → decodes RRC Message or UE ID octet strings
  // FORMAT_1_HDR + FORMAT_2_MSG → log_ind_1_2()
  //   → decodes RRC state changes per UE
}
```

#### `log_ind_1_1`: RRC Message Copy (RS1)

```c
// examples/xApp/c/monitor/xapp_rc_moni.c (log_octet_str_ran_param_value)
// Triggered by ev_trigger_id:
//   id=1 → DL-DCCH (rrcReconfiguration)
//            → decode NR_DL_DCCH_Message
//            → extract masterCellGroup
//            → decode NR_CellGroupConfig
//   id=2,3,4 → UL-DCCH (measurementReport / securityModeComplete / rrcSetupComplete)
//            → decode NR_UL_DCCH_Message
//            → if measurementReport → log_meas_report() [FIXED]
//
// E2SM_RC_RS1_UE_ID:
//   id=4 → "RRC Setup Complete" detected
//   id=5 → "F1" message detected
//   → aper_decode(UEID) → dec_ue_id_asn() → log_ue_id_e2sm[type](ue_id)
```

#### `log_ind_1_2`: UE Info / RRC State Change (RS4)

```c
// examples/xApp/c/monitor/xapp_rc_moni.c (log_ind_1_2)
// Iterates seq_ue_id list
// Per UE: log UE ID + log RAN params
// E2SM_RC_RS4_RRC_STATE_CHANGED_TO:
//   → log_int_ran_param_value_rrc_state(value)
//      RRC_CONNECTED / RRC_INACTIVE / RRC_IDLE
```

### RC Subscription Generation

```c
// examples/xApp/c/monitor/xapp_rc_moni.c (gen_rc_sub_msg)
// Dispatches on report_sty->name:
//
// "Message Copy" (RS1):
//   Event trigger format 1 with 5 message triggers:
//     [0] DL_DCCH cond_id=1  rrcReconfiguration (msg_id=1)
//     [1] UL_DCCH cond_id=2  measurementReport  (msg_id=1)
//     [2] UL_DCCH cond_id=3  securityModeComplete (msg_id=6)
//     [3] UL_DCCH cond_id=4  rrcSetupComplete   (msg_id=3)
//     [4] F1 network interface cond_id=5 (any F1 msg for UE ID)
//   Action definition format 1:
//     param_report_def for "RRC Message" and "UE ID" RAN params
//
// "UE Information" (RS4):
//   Event trigger format 4: RRC_STATE_UE_INFO_CHNG_TRIGGER_TYPE
//     → fill_ue_info_chng() → fill_rrc_state_change()
//        rrc_state transitions: CONNECTED, INACTIVE, IDLE
//   Action definition format 1:
//     param_report_def for "RRC State Changed To" RAN param
```

### `xapp_rc_moni` Call Flow

```
main()
  init_fr_args()
  init_xapp_api()
  sleep(1)
  e2_nodes_xapp_api()
  pthread_mutex_init()
  calloc(hndl)

  for each node:
    get_rc_report_cap(n, RC_id=3)
      find_sm_idx() → check RC_RAN_FUNC_DEF_E
      return n->rf[idx].defn.rc.report
    if rc_report != NULL:
      for each report style:
        gen_rc_sub_msg(report_sty)
          "Message Copy" → ET format 1 (5 triggers) + AD format 1
          "UE Information" → ET format 4 (RRC state) + AD format 1
        report_sm_xapp_api(&n->id, RC_id=3, rc_sub, sm_cb_rc)
          ← sm_cb_rc() [async]
              FORMAT_1+1 → log_ind_1_1()
                → log_octet_str_ran_param_value()
                    DL-DCCH → decode RRCReconfiguration + CellGroupConfig
                    UL-DCCH → decode UL messages (MeasReport → log_meas_report [FIXED])
                    UE_ID   → aper_decode(UEID) → log UE ID
              FORMAT_1+2 → log_ind_1_2()
                → per-UE RRC state log

  xapp_wait_end_api()

  for each node:
    for each handle: rm_report_sm_xapp_api()
  try_stop_xapp_api()
  free_e2_node_arr_xapp()
  pthread_mutex_destroy()
```

---

## Build: RRC ASN.1 CBOR Codec

### `CMakeLists.txt`

**Path:** [`examples/xApp/c/monitor/RRC_MESSAGES/CMakeLists.txt`](../examples/xApp/c/monitor/RRC_MESSAGES/CMakeLists.txt)

```cmake
# examples/xApp/c/monitor/RRC_MESSAGES/CMakeLists.txt (line ~16)
# OLD:
OPTIONS -pdu=all -fcompound-names -gen-UPER -no-gen-BER -no-gen-JER -no-gen-OER -gen-APER -no-gen-example -findirect-choice

# NEW: added -gen-CBOR
OPTIONS -pdu=all -fcompound-names -gen-UPER -no-gen-BER -no-gen-JER -no-gen-OER -gen-APER -gen-CBOR -no-gen-example -findirect-choice
```

### `nr-rrc-17.3.0.cmake`

**Path:** [`examples/xApp/c/monitor/RRC_MESSAGES/nr-rrc-17.3.0.cmake`](../examples/xApp/c/monitor/RRC_MESSAGES/nr-rrc-17.3.0.cmake)

Added 18 CBOR codec source files to `nr_rrc_source`:

```cmake
# examples/xApp/c/monitor/RRC_MESSAGES/nr-rrc-17.3.0.cmake
asn_codecs_prim_cbor.c
BIT_STRING_cbor.c
BOOLEAN_cbor.c
cbor_decoder.c
cbor_encoder.c
cbor_support.c
constr_CHOICE_cbor.c
constr_SEQUENCE_cbor.c
constr_SEQUENCE_OF_cbor.c
constr_SET_OF_cbor.c
ENUMERATED_cbor.c
INTEGER_cbor.c
NativeEnumerated_cbor.c
NativeInteger_cbor.c
NULL_cbor.c
OCTET_STRING_cbor.c
OPEN_TYPE_cbor.c
OPEN_TYPE_print.c   # print helper (not strictly CBOR but added alongside)
```

These files are generated by `asn1c` with the `-gen-CBOR` flag from the NR RRC 17.3.0 ASN.1 grammar. CBOR encoding is an alternative wire format alongside UPER/APER. Required if any upstream component serialises RRC PDUs in CBOR.

---

## Configuration

**Path:** [`flexric.conf`](../flexric.conf)

```ini
# flexric.conf
[NEAR-RIC]
NEAR_RIC_IP = 10.10.10.123   # was: 127.0.0.1
```

Moves Near-RIC from loopback to a real network address. All xApps use this IP to connect via the E42 interface. Must be reachable from the xApp host.

```ini
[XAPP]
DB_DIR = /tmp/   # SQLite3 database directory (unchanged)
```

---

## SQLite3 Wrapper

**Path:** [`src/xApp/db/sqlite3/sqlite3_wrapper.c`](../src/xApp/db/sqlite3/sqlite3_wrapper.c)

**No logic changes.** Only code style normalisation:
- `static\n type fn()` → `static type fn()`
- `ptr*` → `ptr *`
- `struct { } name;` → `struct\n{ } name;`
- Multi-line string literal alignment of SQL statements

Tables defined: `MAC_UE`, `RLC_bearer`, `PDCP_bearer` (visible in diff). Schema unchanged.

---

## E2SM Service Model Reference

| SM | RAN Function ID | Used By |
|----|-----------------|---------|
| KPM v3.0 | 2 | `xapp_kpm_rc`, `xapp_kpm_moni` |
| RC (RAN Control) | 3 | `xapp_kpm_rc` (CONTROL), `xapp_rc_moni` (REPORT) |

### KPM Report Styles Used

| Style | Format | Trigger | UE Filter |
|-------|--------|---------|-----------|
| 1 | FORMAT_1_ACTION_DEFINITION | Periodic (1000 ms) | None |
| 4 | FORMAT_4_ACTION_DEFINITION | Periodic (1000 ms) | S-NSSAI == {0x01,0x01,0x02,0x03} |

### RC Service Styles Used

| Style | Direction | Action | Parameters |
|-------|-----------|--------|------------|
| 1 | REPORT | Message Copy | RRC Message (DL/UL DCCH), UE ID |
| 4 | REPORT | UE Information | RRC State Changed To |
| 2 | CONTROL | PRB Allocation | MIN_PRB=5, MAX_PRB=50 |

### RC Event Triggers (Message Copy)

| cond_id | Type | Class | msg_id | Message |
|---------|------|-------|--------|---------|
| 1 | RRC_MSG | DL_DCCH | 1 | rrcReconfiguration |
| 2 | RRC_MSG | UL_DCCH | 1 | measurementReport |
| 3 | RRC_MSG | UL_DCCH | 6 | securityModeComplete |
| 4 | RRC_MSG | UL_DCCH | 3 | rrcSetupComplete |
| 5 | NETWORK_INTERFACE | F1 | 0 | any F1 msg (for UE ID) |

---

## Thread Safety

Both `xapp_kpm_rc` and `xapp_rc_moni` use a `pthread_mutex_t mtx` to guard shared UE ID state between indication callbacks (async threads) and the main thread:

```c
// examples/xApp/c/kpm_rc/xapp_kpm_rc.c:419-427 (gen_rc_ctrl_style2_msg)
{
  lock_guard(&mtx);
  rc_ctrl.hdr.frmt_1.ue_id = cp_ue_id_e2sm(&ue_id);  // read shared ue_id safely
}

// examples/xApp/c/monitor/xapp_rc_moni.c (log_ind_1_1, log_ind_1_2)
{
  lock_guard(&mtx);
  // iterate ran params — write/read shared state
}
```

`lock_guard` is a RAII-style macro from `src/util/alg_ds/ds/lock_guard/lock_guard.h`.

---

## Memory Management Conventions

All heap allocations use `calloc`/`ecalloc` (zero-initialised). Every allocated field is `assert`-guarded:

```c
p->ran_param_val.flag_false = calloc(1, sizeof(ran_parameter_value_t));
assert(p->ran_param_val.flag_false != NULL && "Memory exhausted");
```

Cleanup is handled by dedicated free functions:
- `free_kpm_sub_data(&kpm_sub)`
- `free_rc_ctrl_req_data(&rc_ctrl)`
- `free_rc_sub_data(rc_sub)`
- `free_e2_node_arr_xapp(&nodes)`
- `free_ue_id_e2sm(&ue_id)` (in callback)
- `ASN_STRUCT_FREE()` for all ASN.1 decoded structures
