# sandbox_telemetry_parse — 2026-12-17 15:28:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4873030 lines=10584
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4751 |
| `process_role_sample` | 4751 |
| `store_fuse_start` | 1072 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4751} |
| `chromeGpuPssKb` | {'int': 4751} |
| `chromeOtherPssKb` | {'int': 4751} |
| `chromeProcesses` | {'int': 4751} |
| `chromeProfiles` | {'int': 4751} |
| `chromeRendererMaxPssKb` | {'int': 4751} |
| `chromeRendererPssKb` | {'int': 4751} |
| `chromeRenderers` | {'int': 4751} |
| `chromeTabs` | {'int': 4751} |
| `chromeTabsProbedProfiles` | {'int': 4751} |
| `chromeUtilityPssKb` | {'int': 4751} |
| `desktopPssKb` | {'int': 4751} |
| `hostPssKb` | {'int': 4751} |
| `kind` | {'str': 4751} |
| `memAvailableKb` | {'int': 4751} |
| `memTotalKb` | {'int': 4751} |
| `otherPssKb` | {'int': 4751} |
| `processes` | {'int': 4751} |
| `pssFallbackProcesses` | {'int': 4751} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4751} |
| `boundedLogPssKb` | {'int': 4751} |
| `boxNodeOtherPssKb` | {'int': 4751} |
| `cookiePersistPssKb` | {'int': 4751} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4751} |
| `execDaemonWindowProcesses` | {'int': 4751} |
| `execDaemonWindowPssKb` | {'int': 4751} |
| `kind` | {'str': 4751} |
| `playwrightServerPssKb` | {'int': 4751} |
| `playwrightWorkerPssKb` | {'int': 4751} |
| `sandHostPssKb` | {'int': 4751} |
| `sessionSyncPssKb` | {'int': 4751} |
| `supervisorPssKb` | {'int': 4751} |
| `uaGovernorPssKb` | {'int': 4751} |
| `unrecognizedNodeProcesses` | {'int': 4751} |
| `unrecognizedNodePssKb` | {'int': 4751} |
| `webBotAuthPssKb` | {'int': 4751} |
| `windowRouterPssKb` | {'int': 4751} |
| `xfcePanelPssKb` | {'int': 4751} |
| `xvfbPssKb` | {'int': 4751} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1072} |
| `kind` | {'str': 1072} |
| `source` | {'str': 1072} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4751 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
