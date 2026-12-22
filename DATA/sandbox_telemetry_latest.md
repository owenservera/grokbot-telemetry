# sandbox_telemetry_parse — 2026-12-22 14:33:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7642776 lines=16577
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7457 |
| `process_role_sample` | 7457 |
| `store_fuse_start` | 1651 |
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
| `chromeBrowserPssKb` | {'int': 7457} |
| `chromeGpuPssKb` | {'int': 7457} |
| `chromeOtherPssKb` | {'int': 7457} |
| `chromeProcesses` | {'int': 7457} |
| `chromeProfiles` | {'int': 7457} |
| `chromeRendererMaxPssKb` | {'int': 7457} |
| `chromeRendererPssKb` | {'int': 7457} |
| `chromeRenderers` | {'int': 7457} |
| `chromeTabs` | {'int': 7457} |
| `chromeTabsProbedProfiles` | {'int': 7457} |
| `chromeUtilityPssKb` | {'int': 7457} |
| `desktopPssKb` | {'int': 7457} |
| `hostPssKb` | {'int': 7457} |
| `kind` | {'str': 7457} |
| `memAvailableKb` | {'int': 7457} |
| `memTotalKb` | {'int': 7457} |
| `otherPssKb` | {'int': 7457} |
| `processes` | {'int': 7457} |
| `pssFallbackProcesses` | {'int': 7457} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7457} |
| `boundedLogPssKb` | {'int': 7457} |
| `boxNodeOtherPssKb` | {'int': 7457} |
| `cookiePersistPssKb` | {'int': 7457} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7457} |
| `execDaemonWindowProcesses` | {'int': 7457} |
| `execDaemonWindowPssKb` | {'int': 7457} |
| `kind` | {'str': 7457} |
| `playwrightServerPssKb` | {'int': 7457} |
| `playwrightWorkerPssKb` | {'int': 7457} |
| `sandHostPssKb` | {'int': 7457} |
| `sessionSyncPssKb` | {'int': 7457} |
| `supervisorPssKb` | {'int': 7457} |
| `uaGovernorPssKb` | {'int': 7457} |
| `unrecognizedNodeProcesses` | {'int': 7457} |
| `unrecognizedNodePssKb` | {'int': 7457} |
| `webBotAuthPssKb` | {'int': 7457} |
| `windowRouterPssKb` | {'int': 7457} |
| `xfcePanelPssKb` | {'int': 7457} |
| `xvfbPssKb` | {'int': 7457} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1651} |
| `kind` | {'str': 1651} |
| `source` | {'str': 1651} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7457 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
