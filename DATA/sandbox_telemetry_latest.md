# sandbox_telemetry_parse — 2026-12-22 20:08:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7865172 lines=17062
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7673 |
| `process_role_sample` | 7673 |
| `store_fuse_start` | 1704 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 7673} |
| `chromeGpuPssKb` | {'int': 7673} |
| `chromeOtherPssKb` | {'int': 7673} |
| `chromeProcesses` | {'int': 7673} |
| `chromeProfiles` | {'int': 7673} |
| `chromeRendererMaxPssKb` | {'int': 7673} |
| `chromeRendererPssKb` | {'int': 7673} |
| `chromeRenderers` | {'int': 7673} |
| `chromeTabs` | {'int': 7673} |
| `chromeTabsProbedProfiles` | {'int': 7673} |
| `chromeUtilityPssKb` | {'int': 7673} |
| `desktopPssKb` | {'int': 7673} |
| `hostPssKb` | {'int': 7673} |
| `kind` | {'str': 7673} |
| `memAvailableKb` | {'int': 7673} |
| `memTotalKb` | {'int': 7673} |
| `otherPssKb` | {'int': 7673} |
| `processes` | {'int': 7673} |
| `pssFallbackProcesses` | {'int': 7673} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7673} |
| `boundedLogPssKb` | {'int': 7673} |
| `boxNodeOtherPssKb` | {'int': 7673} |
| `cookiePersistPssKb` | {'int': 7673} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7673} |
| `execDaemonWindowProcesses` | {'int': 7673} |
| `execDaemonWindowPssKb` | {'int': 7673} |
| `kind` | {'str': 7673} |
| `playwrightServerPssKb` | {'int': 7673} |
| `playwrightWorkerPssKb` | {'int': 7673} |
| `sandHostPssKb` | {'int': 7673} |
| `sessionSyncPssKb` | {'int': 7673} |
| `supervisorPssKb` | {'int': 7673} |
| `uaGovernorPssKb` | {'int': 7673} |
| `unrecognizedNodeProcesses` | {'int': 7673} |
| `unrecognizedNodePssKb` | {'int': 7673} |
| `webBotAuthPssKb` | {'int': 7673} |
| `windowRouterPssKb` | {'int': 7673} |
| `xfcePanelPssKb` | {'int': 7673} |
| `xvfbPssKb` | {'int': 7673} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1704} |
| `kind` | {'str': 1704} |
| `source` | {'str': 1704} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7673 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
