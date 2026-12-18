# sandbox_telemetry_parse — 2026-12-18 06:44:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5545074 lines=12030
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5407 |
| `process_role_sample` | 5407 |
| `store_fuse_start` | 1206 |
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
| `chromeBrowserPssKb` | {'int': 5407} |
| `chromeGpuPssKb` | {'int': 5407} |
| `chromeOtherPssKb` | {'int': 5407} |
| `chromeProcesses` | {'int': 5407} |
| `chromeProfiles` | {'int': 5407} |
| `chromeRendererMaxPssKb` | {'int': 5407} |
| `chromeRendererPssKb` | {'int': 5407} |
| `chromeRenderers` | {'int': 5407} |
| `chromeTabs` | {'int': 5407} |
| `chromeTabsProbedProfiles` | {'int': 5407} |
| `chromeUtilityPssKb` | {'int': 5407} |
| `desktopPssKb` | {'int': 5407} |
| `hostPssKb` | {'int': 5407} |
| `kind` | {'str': 5407} |
| `memAvailableKb` | {'int': 5407} |
| `memTotalKb` | {'int': 5407} |
| `otherPssKb` | {'int': 5407} |
| `processes` | {'int': 5407} |
| `pssFallbackProcesses` | {'int': 5407} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5407} |
| `boundedLogPssKb` | {'int': 5407} |
| `boxNodeOtherPssKb` | {'int': 5407} |
| `cookiePersistPssKb` | {'int': 5407} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5407} |
| `execDaemonWindowProcesses` | {'int': 5407} |
| `execDaemonWindowPssKb` | {'int': 5407} |
| `kind` | {'str': 5407} |
| `playwrightServerPssKb` | {'int': 5407} |
| `playwrightWorkerPssKb` | {'int': 5407} |
| `sandHostPssKb` | {'int': 5407} |
| `sessionSyncPssKb` | {'int': 5407} |
| `supervisorPssKb` | {'int': 5407} |
| `uaGovernorPssKb` | {'int': 5407} |
| `unrecognizedNodeProcesses` | {'int': 5407} |
| `unrecognizedNodePssKb` | {'int': 5407} |
| `webBotAuthPssKb` | {'int': 5407} |
| `windowRouterPssKb` | {'int': 5407} |
| `xfcePanelPssKb` | {'int': 5407} |
| `xvfbPssKb` | {'int': 5407} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1206} |
| `kind` | {'str': 1206} |
| `source` | {'str': 1206} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5407 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
