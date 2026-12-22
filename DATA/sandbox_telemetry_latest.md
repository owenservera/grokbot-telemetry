# sandbox_telemetry_parse — 2026-12-22 06:18:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7310360 lines=15852
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7134 |
| `process_role_sample` | 7134 |
| `store_fuse_start` | 1572 |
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
| `chromeBrowserPssKb` | {'int': 7134} |
| `chromeGpuPssKb` | {'int': 7134} |
| `chromeOtherPssKb` | {'int': 7134} |
| `chromeProcesses` | {'int': 7134} |
| `chromeProfiles` | {'int': 7134} |
| `chromeRendererMaxPssKb` | {'int': 7134} |
| `chromeRendererPssKb` | {'int': 7134} |
| `chromeRenderers` | {'int': 7134} |
| `chromeTabs` | {'int': 7134} |
| `chromeTabsProbedProfiles` | {'int': 7134} |
| `chromeUtilityPssKb` | {'int': 7134} |
| `desktopPssKb` | {'int': 7134} |
| `hostPssKb` | {'int': 7134} |
| `kind` | {'str': 7134} |
| `memAvailableKb` | {'int': 7134} |
| `memTotalKb` | {'int': 7134} |
| `otherPssKb` | {'int': 7134} |
| `processes` | {'int': 7134} |
| `pssFallbackProcesses` | {'int': 7134} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7134} |
| `boundedLogPssKb` | {'int': 7134} |
| `boxNodeOtherPssKb` | {'int': 7134} |
| `cookiePersistPssKb` | {'int': 7134} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7134} |
| `execDaemonWindowProcesses` | {'int': 7134} |
| `execDaemonWindowPssKb` | {'int': 7134} |
| `kind` | {'str': 7134} |
| `playwrightServerPssKb` | {'int': 7134} |
| `playwrightWorkerPssKb` | {'int': 7134} |
| `sandHostPssKb` | {'int': 7134} |
| `sessionSyncPssKb` | {'int': 7134} |
| `supervisorPssKb` | {'int': 7134} |
| `uaGovernorPssKb` | {'int': 7134} |
| `unrecognizedNodeProcesses` | {'int': 7134} |
| `unrecognizedNodePssKb` | {'int': 7134} |
| `webBotAuthPssKb` | {'int': 7134} |
| `windowRouterPssKb` | {'int': 7134} |
| `xfcePanelPssKb` | {'int': 7134} |
| `xvfbPssKb` | {'int': 7134} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1572} |
| `kind` | {'str': 1572} |
| `source` | {'str': 1572} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7134 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
