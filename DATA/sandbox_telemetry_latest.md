# sandbox_telemetry_parse — 2026-12-23 02:50:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8133181 lines=17650
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7933 |
| `process_role_sample` | 7933 |
| `store_fuse_start` | 1772 |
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
| `chromeBrowserPssKb` | {'int': 7933} |
| `chromeGpuPssKb` | {'int': 7933} |
| `chromeOtherPssKb` | {'int': 7933} |
| `chromeProcesses` | {'int': 7933} |
| `chromeProfiles` | {'int': 7933} |
| `chromeRendererMaxPssKb` | {'int': 7933} |
| `chromeRendererPssKb` | {'int': 7933} |
| `chromeRenderers` | {'int': 7933} |
| `chromeTabs` | {'int': 7933} |
| `chromeTabsProbedProfiles` | {'int': 7933} |
| `chromeUtilityPssKb` | {'int': 7933} |
| `desktopPssKb` | {'int': 7933} |
| `hostPssKb` | {'int': 7933} |
| `kind` | {'str': 7933} |
| `memAvailableKb` | {'int': 7933} |
| `memTotalKb` | {'int': 7933} |
| `otherPssKb` | {'int': 7933} |
| `processes` | {'int': 7933} |
| `pssFallbackProcesses` | {'int': 7933} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7933} |
| `boundedLogPssKb` | {'int': 7933} |
| `boxNodeOtherPssKb` | {'int': 7933} |
| `cookiePersistPssKb` | {'int': 7933} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7933} |
| `execDaemonWindowProcesses` | {'int': 7933} |
| `execDaemonWindowPssKb` | {'int': 7933} |
| `kind` | {'str': 7933} |
| `playwrightServerPssKb` | {'int': 7933} |
| `playwrightWorkerPssKb` | {'int': 7933} |
| `sandHostPssKb` | {'int': 7933} |
| `sessionSyncPssKb` | {'int': 7933} |
| `supervisorPssKb` | {'int': 7933} |
| `uaGovernorPssKb` | {'int': 7933} |
| `unrecognizedNodeProcesses` | {'int': 7933} |
| `unrecognizedNodePssKb` | {'int': 7933} |
| `webBotAuthPssKb` | {'int': 7933} |
| `windowRouterPssKb` | {'int': 7933} |
| `xfcePanelPssKb` | {'int': 7933} |
| `xvfbPssKb` | {'int': 7933} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1772} |
| `kind` | {'str': 1772} |
| `source` | {'str': 1772} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7933 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
