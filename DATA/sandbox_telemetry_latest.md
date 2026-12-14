# sandbox_telemetry_parse — 2026-12-14 15:09:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1671958 lines=3695
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1633 |
| `process_role_sample` | 1633 |
| `store_fuse_start` | 421 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1633} |
| `chromeGpuPssKb` | {'int': 1633} |
| `chromeOtherPssKb` | {'int': 1633} |
| `chromeProcesses` | {'int': 1633} |
| `chromeProfiles` | {'int': 1633} |
| `chromeRendererMaxPssKb` | {'int': 1633} |
| `chromeRendererPssKb` | {'int': 1633} |
| `chromeRenderers` | {'int': 1633} |
| `chromeTabs` | {'int': 1633} |
| `chromeTabsProbedProfiles` | {'int': 1633} |
| `chromeUtilityPssKb` | {'int': 1633} |
| `desktopPssKb` | {'int': 1633} |
| `hostPssKb` | {'int': 1633} |
| `kind` | {'str': 1633} |
| `memAvailableKb` | {'int': 1633} |
| `memTotalKb` | {'int': 1633} |
| `otherPssKb` | {'int': 1633} |
| `processes` | {'int': 1633} |
| `pssFallbackProcesses` | {'int': 1633} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1633} |
| `boundedLogPssKb` | {'int': 1633} |
| `boxNodeOtherPssKb` | {'int': 1633} |
| `cookiePersistPssKb` | {'int': 1633} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1633} |
| `execDaemonWindowProcesses` | {'int': 1633} |
| `execDaemonWindowPssKb` | {'int': 1633} |
| `kind` | {'str': 1633} |
| `playwrightServerPssKb` | {'int': 1633} |
| `playwrightWorkerPssKb` | {'int': 1633} |
| `sandHostPssKb` | {'int': 1633} |
| `sessionSyncPssKb` | {'int': 1633} |
| `supervisorPssKb` | {'int': 1633} |
| `uaGovernorPssKb` | {'int': 1633} |
| `unrecognizedNodeProcesses` | {'int': 1633} |
| `unrecognizedNodePssKb` | {'int': 1633} |
| `webBotAuthPssKb` | {'int': 1633} |
| `windowRouterPssKb` | {'int': 1633} |
| `xfcePanelPssKb` | {'int': 1633} |
| `xvfbPssKb` | {'int': 1633} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 421} |
| `kind` | {'str': 421} |
| `source` | {'str': 421} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1633 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
