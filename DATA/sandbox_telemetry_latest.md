# sandbox_telemetry_parse — 2026-12-14 14:27:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1644135 lines=3634
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1606 |
| `process_role_sample` | 1606 |
| `store_fuse_start` | 414 |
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
| `chromeBrowserPssKb` | {'int': 1606} |
| `chromeGpuPssKb` | {'int': 1606} |
| `chromeOtherPssKb` | {'int': 1606} |
| `chromeProcesses` | {'int': 1606} |
| `chromeProfiles` | {'int': 1606} |
| `chromeRendererMaxPssKb` | {'int': 1606} |
| `chromeRendererPssKb` | {'int': 1606} |
| `chromeRenderers` | {'int': 1606} |
| `chromeTabs` | {'int': 1606} |
| `chromeTabsProbedProfiles` | {'int': 1606} |
| `chromeUtilityPssKb` | {'int': 1606} |
| `desktopPssKb` | {'int': 1606} |
| `hostPssKb` | {'int': 1606} |
| `kind` | {'str': 1606} |
| `memAvailableKb` | {'int': 1606} |
| `memTotalKb` | {'int': 1606} |
| `otherPssKb` | {'int': 1606} |
| `processes` | {'int': 1606} |
| `pssFallbackProcesses` | {'int': 1606} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1606} |
| `boundedLogPssKb` | {'int': 1606} |
| `boxNodeOtherPssKb` | {'int': 1606} |
| `cookiePersistPssKb` | {'int': 1606} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1606} |
| `execDaemonWindowProcesses` | {'int': 1606} |
| `execDaemonWindowPssKb` | {'int': 1606} |
| `kind` | {'str': 1606} |
| `playwrightServerPssKb` | {'int': 1606} |
| `playwrightWorkerPssKb` | {'int': 1606} |
| `sandHostPssKb` | {'int': 1606} |
| `sessionSyncPssKb` | {'int': 1606} |
| `supervisorPssKb` | {'int': 1606} |
| `uaGovernorPssKb` | {'int': 1606} |
| `unrecognizedNodeProcesses` | {'int': 1606} |
| `unrecognizedNodePssKb` | {'int': 1606} |
| `webBotAuthPssKb` | {'int': 1606} |
| `windowRouterPssKb` | {'int': 1606} |
| `xfcePanelPssKb` | {'int': 1606} |
| `xvfbPssKb` | {'int': 1606} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 414} |
| `kind` | {'str': 414} |
| `source` | {'str': 414} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1606 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
