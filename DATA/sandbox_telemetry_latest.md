# sandbox_telemetry_parse — 2026-12-21 16:27:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6710942 lines=14559
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6547 |
| `process_role_sample` | 6547 |
| `store_fuse_start` | 1453 |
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
| `chromeBrowserPssKb` | {'int': 6547} |
| `chromeGpuPssKb` | {'int': 6547} |
| `chromeOtherPssKb` | {'int': 6547} |
| `chromeProcesses` | {'int': 6547} |
| `chromeProfiles` | {'int': 6547} |
| `chromeRendererMaxPssKb` | {'int': 6547} |
| `chromeRendererPssKb` | {'int': 6547} |
| `chromeRenderers` | {'int': 6547} |
| `chromeTabs` | {'int': 6547} |
| `chromeTabsProbedProfiles` | {'int': 6547} |
| `chromeUtilityPssKb` | {'int': 6547} |
| `desktopPssKb` | {'int': 6547} |
| `hostPssKb` | {'int': 6547} |
| `kind` | {'str': 6547} |
| `memAvailableKb` | {'int': 6547} |
| `memTotalKb` | {'int': 6547} |
| `otherPssKb` | {'int': 6547} |
| `processes` | {'int': 6547} |
| `pssFallbackProcesses` | {'int': 6547} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6547} |
| `boundedLogPssKb` | {'int': 6547} |
| `boxNodeOtherPssKb` | {'int': 6547} |
| `cookiePersistPssKb` | {'int': 6547} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6547} |
| `execDaemonWindowProcesses` | {'int': 6547} |
| `execDaemonWindowPssKb` | {'int': 6547} |
| `kind` | {'str': 6547} |
| `playwrightServerPssKb` | {'int': 6547} |
| `playwrightWorkerPssKb` | {'int': 6547} |
| `sandHostPssKb` | {'int': 6547} |
| `sessionSyncPssKb` | {'int': 6547} |
| `supervisorPssKb` | {'int': 6547} |
| `uaGovernorPssKb` | {'int': 6547} |
| `unrecognizedNodeProcesses` | {'int': 6547} |
| `unrecognizedNodePssKb` | {'int': 6547} |
| `webBotAuthPssKb` | {'int': 6547} |
| `windowRouterPssKb` | {'int': 6547} |
| `xfcePanelPssKb` | {'int': 6547} |
| `xvfbPssKb` | {'int': 6547} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1453} |
| `kind` | {'str': 1453} |
| `source` | {'str': 1453} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6547 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
