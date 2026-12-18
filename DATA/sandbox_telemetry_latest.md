# sandbox_telemetry_parse — 2026-12-18 11:51:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5775639 lines=12524
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5633 |
| `process_role_sample` | 5633 |
| `store_fuse_start` | 1248 |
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
| `chromeBrowserPssKb` | {'int': 5633} |
| `chromeGpuPssKb` | {'int': 5633} |
| `chromeOtherPssKb` | {'int': 5633} |
| `chromeProcesses` | {'int': 5633} |
| `chromeProfiles` | {'int': 5633} |
| `chromeRendererMaxPssKb` | {'int': 5633} |
| `chromeRendererPssKb` | {'int': 5633} |
| `chromeRenderers` | {'int': 5633} |
| `chromeTabs` | {'int': 5633} |
| `chromeTabsProbedProfiles` | {'int': 5633} |
| `chromeUtilityPssKb` | {'int': 5633} |
| `desktopPssKb` | {'int': 5633} |
| `hostPssKb` | {'int': 5633} |
| `kind` | {'str': 5633} |
| `memAvailableKb` | {'int': 5633} |
| `memTotalKb` | {'int': 5633} |
| `otherPssKb` | {'int': 5633} |
| `processes` | {'int': 5633} |
| `pssFallbackProcesses` | {'int': 5633} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5633} |
| `boundedLogPssKb` | {'int': 5633} |
| `boxNodeOtherPssKb` | {'int': 5633} |
| `cookiePersistPssKb` | {'int': 5633} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5633} |
| `execDaemonWindowProcesses` | {'int': 5633} |
| `execDaemonWindowPssKb` | {'int': 5633} |
| `kind` | {'str': 5633} |
| `playwrightServerPssKb` | {'int': 5633} |
| `playwrightWorkerPssKb` | {'int': 5633} |
| `sandHostPssKb` | {'int': 5633} |
| `sessionSyncPssKb` | {'int': 5633} |
| `supervisorPssKb` | {'int': 5633} |
| `uaGovernorPssKb` | {'int': 5633} |
| `unrecognizedNodeProcesses` | {'int': 5633} |
| `unrecognizedNodePssKb` | {'int': 5633} |
| `webBotAuthPssKb` | {'int': 5633} |
| `windowRouterPssKb` | {'int': 5633} |
| `xfcePanelPssKb` | {'int': 5633} |
| `xvfbPssKb` | {'int': 5633} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1248} |
| `kind` | {'str': 1248} |
| `source` | {'str': 1248} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5633 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
