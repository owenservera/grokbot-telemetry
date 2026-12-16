# sandbox_telemetry_parse — 2026-12-16 04:28:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3283127 lines=7184
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3201 |
| `process_role_sample` | 3201 |
| `store_fuse_start` | 772 |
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
| `chromeBrowserPssKb` | {'int': 3201} |
| `chromeGpuPssKb` | {'int': 3201} |
| `chromeOtherPssKb` | {'int': 3201} |
| `chromeProcesses` | {'int': 3201} |
| `chromeProfiles` | {'int': 3201} |
| `chromeRendererMaxPssKb` | {'int': 3201} |
| `chromeRendererPssKb` | {'int': 3201} |
| `chromeRenderers` | {'int': 3201} |
| `chromeTabs` | {'int': 3201} |
| `chromeTabsProbedProfiles` | {'int': 3201} |
| `chromeUtilityPssKb` | {'int': 3201} |
| `desktopPssKb` | {'int': 3201} |
| `hostPssKb` | {'int': 3201} |
| `kind` | {'str': 3201} |
| `memAvailableKb` | {'int': 3201} |
| `memTotalKb` | {'int': 3201} |
| `otherPssKb` | {'int': 3201} |
| `processes` | {'int': 3201} |
| `pssFallbackProcesses` | {'int': 3201} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3201} |
| `boundedLogPssKb` | {'int': 3201} |
| `boxNodeOtherPssKb` | {'int': 3201} |
| `cookiePersistPssKb` | {'int': 3201} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3201} |
| `execDaemonWindowProcesses` | {'int': 3201} |
| `execDaemonWindowPssKb` | {'int': 3201} |
| `kind` | {'str': 3201} |
| `playwrightServerPssKb` | {'int': 3201} |
| `playwrightWorkerPssKb` | {'int': 3201} |
| `sandHostPssKb` | {'int': 3201} |
| `sessionSyncPssKb` | {'int': 3201} |
| `supervisorPssKb` | {'int': 3201} |
| `uaGovernorPssKb` | {'int': 3201} |
| `unrecognizedNodeProcesses` | {'int': 3201} |
| `unrecognizedNodePssKb` | {'int': 3201} |
| `webBotAuthPssKb` | {'int': 3201} |
| `windowRouterPssKb` | {'int': 3201} |
| `xfcePanelPssKb` | {'int': 3201} |
| `xvfbPssKb` | {'int': 3201} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 772} |
| `kind` | {'str': 772} |
| `source` | {'str': 772} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3201 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
