# sandbox_telemetry_parse — 2026-12-21 21:25:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6934124 lines=15034
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6766 |
| `process_role_sample` | 6766 |
| `store_fuse_start` | 1490 |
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
| `chromeBrowserPssKb` | {'int': 6766} |
| `chromeGpuPssKb` | {'int': 6766} |
| `chromeOtherPssKb` | {'int': 6766} |
| `chromeProcesses` | {'int': 6766} |
| `chromeProfiles` | {'int': 6766} |
| `chromeRendererMaxPssKb` | {'int': 6766} |
| `chromeRendererPssKb` | {'int': 6766} |
| `chromeRenderers` | {'int': 6766} |
| `chromeTabs` | {'int': 6766} |
| `chromeTabsProbedProfiles` | {'int': 6766} |
| `chromeUtilityPssKb` | {'int': 6766} |
| `desktopPssKb` | {'int': 6766} |
| `hostPssKb` | {'int': 6766} |
| `kind` | {'str': 6766} |
| `memAvailableKb` | {'int': 6766} |
| `memTotalKb` | {'int': 6766} |
| `otherPssKb` | {'int': 6766} |
| `processes` | {'int': 6766} |
| `pssFallbackProcesses` | {'int': 6766} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6766} |
| `boundedLogPssKb` | {'int': 6766} |
| `boxNodeOtherPssKb` | {'int': 6766} |
| `cookiePersistPssKb` | {'int': 6766} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6766} |
| `execDaemonWindowProcesses` | {'int': 6766} |
| `execDaemonWindowPssKb` | {'int': 6766} |
| `kind` | {'str': 6766} |
| `playwrightServerPssKb` | {'int': 6766} |
| `playwrightWorkerPssKb` | {'int': 6766} |
| `sandHostPssKb` | {'int': 6766} |
| `sessionSyncPssKb` | {'int': 6766} |
| `supervisorPssKb` | {'int': 6766} |
| `uaGovernorPssKb` | {'int': 6766} |
| `unrecognizedNodeProcesses` | {'int': 6766} |
| `unrecognizedNodePssKb` | {'int': 6766} |
| `webBotAuthPssKb` | {'int': 6766} |
| `windowRouterPssKb` | {'int': 6766} |
| `xfcePanelPssKb` | {'int': 6766} |
| `xvfbPssKb` | {'int': 6766} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1490} |
| `kind` | {'str': 1490} |
| `source` | {'str': 1490} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6766 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
