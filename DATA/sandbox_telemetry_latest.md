# sandbox_telemetry_parse — 2026-12-19 02:40:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6392625 lines=13869
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6236 |
| `process_role_sample` | 6236 |
| `store_fuse_start` | 1387 |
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
| `chromeBrowserPssKb` | {'int': 6236} |
| `chromeGpuPssKb` | {'int': 6236} |
| `chromeOtherPssKb` | {'int': 6236} |
| `chromeProcesses` | {'int': 6236} |
| `chromeProfiles` | {'int': 6236} |
| `chromeRendererMaxPssKb` | {'int': 6236} |
| `chromeRendererPssKb` | {'int': 6236} |
| `chromeRenderers` | {'int': 6236} |
| `chromeTabs` | {'int': 6236} |
| `chromeTabsProbedProfiles` | {'int': 6236} |
| `chromeUtilityPssKb` | {'int': 6236} |
| `desktopPssKb` | {'int': 6236} |
| `hostPssKb` | {'int': 6236} |
| `kind` | {'str': 6236} |
| `memAvailableKb` | {'int': 6236} |
| `memTotalKb` | {'int': 6236} |
| `otherPssKb` | {'int': 6236} |
| `processes` | {'int': 6236} |
| `pssFallbackProcesses` | {'int': 6236} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6236} |
| `boundedLogPssKb` | {'int': 6236} |
| `boxNodeOtherPssKb` | {'int': 6236} |
| `cookiePersistPssKb` | {'int': 6236} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6236} |
| `execDaemonWindowProcesses` | {'int': 6236} |
| `execDaemonWindowPssKb` | {'int': 6236} |
| `kind` | {'str': 6236} |
| `playwrightServerPssKb` | {'int': 6236} |
| `playwrightWorkerPssKb` | {'int': 6236} |
| `sandHostPssKb` | {'int': 6236} |
| `sessionSyncPssKb` | {'int': 6236} |
| `supervisorPssKb` | {'int': 6236} |
| `uaGovernorPssKb` | {'int': 6236} |
| `unrecognizedNodeProcesses` | {'int': 6236} |
| `unrecognizedNodePssKb` | {'int': 6236} |
| `webBotAuthPssKb` | {'int': 6236} |
| `windowRouterPssKb` | {'int': 6236} |
| `xfcePanelPssKb` | {'int': 6236} |
| `xvfbPssKb` | {'int': 6236} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1387} |
| `kind` | {'str': 1387} |
| `source` | {'str': 1387} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6236 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
