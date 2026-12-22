# sandbox_telemetry_parse — 2026-12-22 02:04:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7129584 lines=15461
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6957 |
| `process_role_sample` | 6957 |
| `store_fuse_start` | 1535 |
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
| `chromeBrowserPssKb` | {'int': 6957} |
| `chromeGpuPssKb` | {'int': 6957} |
| `chromeOtherPssKb` | {'int': 6957} |
| `chromeProcesses` | {'int': 6957} |
| `chromeProfiles` | {'int': 6957} |
| `chromeRendererMaxPssKb` | {'int': 6957} |
| `chromeRendererPssKb` | {'int': 6957} |
| `chromeRenderers` | {'int': 6957} |
| `chromeTabs` | {'int': 6957} |
| `chromeTabsProbedProfiles` | {'int': 6957} |
| `chromeUtilityPssKb` | {'int': 6957} |
| `desktopPssKb` | {'int': 6957} |
| `hostPssKb` | {'int': 6957} |
| `kind` | {'str': 6957} |
| `memAvailableKb` | {'int': 6957} |
| `memTotalKb` | {'int': 6957} |
| `otherPssKb` | {'int': 6957} |
| `processes` | {'int': 6957} |
| `pssFallbackProcesses` | {'int': 6957} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6957} |
| `boundedLogPssKb` | {'int': 6957} |
| `boxNodeOtherPssKb` | {'int': 6957} |
| `cookiePersistPssKb` | {'int': 6957} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6957} |
| `execDaemonWindowProcesses` | {'int': 6957} |
| `execDaemonWindowPssKb` | {'int': 6957} |
| `kind` | {'str': 6957} |
| `playwrightServerPssKb` | {'int': 6957} |
| `playwrightWorkerPssKb` | {'int': 6957} |
| `sandHostPssKb` | {'int': 6957} |
| `sessionSyncPssKb` | {'int': 6957} |
| `supervisorPssKb` | {'int': 6957} |
| `uaGovernorPssKb` | {'int': 6957} |
| `unrecognizedNodeProcesses` | {'int': 6957} |
| `unrecognizedNodePssKb` | {'int': 6957} |
| `webBotAuthPssKb` | {'int': 6957} |
| `windowRouterPssKb` | {'int': 6957} |
| `xfcePanelPssKb` | {'int': 6957} |
| `xvfbPssKb` | {'int': 6957} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1535} |
| `kind` | {'str': 1535} |
| `source` | {'str': 1535} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6957 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
