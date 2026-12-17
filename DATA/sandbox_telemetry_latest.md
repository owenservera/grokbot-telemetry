# sandbox_telemetry_parse — 2026-12-17 21:42:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5151364 lines=11185
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5022 |
| `process_role_sample` | 5022 |
| `store_fuse_start` | 1131 |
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
| `chromeBrowserPssKb` | {'int': 5022} |
| `chromeGpuPssKb` | {'int': 5022} |
| `chromeOtherPssKb` | {'int': 5022} |
| `chromeProcesses` | {'int': 5022} |
| `chromeProfiles` | {'int': 5022} |
| `chromeRendererMaxPssKb` | {'int': 5022} |
| `chromeRendererPssKb` | {'int': 5022} |
| `chromeRenderers` | {'int': 5022} |
| `chromeTabs` | {'int': 5022} |
| `chromeTabsProbedProfiles` | {'int': 5022} |
| `chromeUtilityPssKb` | {'int': 5022} |
| `desktopPssKb` | {'int': 5022} |
| `hostPssKb` | {'int': 5022} |
| `kind` | {'str': 5022} |
| `memAvailableKb` | {'int': 5022} |
| `memTotalKb` | {'int': 5022} |
| `otherPssKb` | {'int': 5022} |
| `processes` | {'int': 5022} |
| `pssFallbackProcesses` | {'int': 5022} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5022} |
| `boundedLogPssKb` | {'int': 5022} |
| `boxNodeOtherPssKb` | {'int': 5022} |
| `cookiePersistPssKb` | {'int': 5022} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5022} |
| `execDaemonWindowProcesses` | {'int': 5022} |
| `execDaemonWindowPssKb` | {'int': 5022} |
| `kind` | {'str': 5022} |
| `playwrightServerPssKb` | {'int': 5022} |
| `playwrightWorkerPssKb` | {'int': 5022} |
| `sandHostPssKb` | {'int': 5022} |
| `sessionSyncPssKb` | {'int': 5022} |
| `supervisorPssKb` | {'int': 5022} |
| `uaGovernorPssKb` | {'int': 5022} |
| `unrecognizedNodeProcesses` | {'int': 5022} |
| `unrecognizedNodePssKb` | {'int': 5022} |
| `webBotAuthPssKb` | {'int': 5022} |
| `windowRouterPssKb` | {'int': 5022} |
| `xfcePanelPssKb` | {'int': 5022} |
| `xvfbPssKb` | {'int': 5022} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1131} |
| `kind` | {'str': 1131} |
| `source` | {'str': 1131} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5022 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
