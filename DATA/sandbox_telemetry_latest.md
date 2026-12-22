# sandbox_telemetry_parse — 2026-12-22 09:30:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7442224 lines=16142
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7262 |
| `process_role_sample` | 7262 |
| `store_fuse_start` | 1606 |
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
| `chromeBrowserPssKb` | {'int': 7262} |
| `chromeGpuPssKb` | {'int': 7262} |
| `chromeOtherPssKb` | {'int': 7262} |
| `chromeProcesses` | {'int': 7262} |
| `chromeProfiles` | {'int': 7262} |
| `chromeRendererMaxPssKb` | {'int': 7262} |
| `chromeRendererPssKb` | {'int': 7262} |
| `chromeRenderers` | {'int': 7262} |
| `chromeTabs` | {'int': 7262} |
| `chromeTabsProbedProfiles` | {'int': 7262} |
| `chromeUtilityPssKb` | {'int': 7262} |
| `desktopPssKb` | {'int': 7262} |
| `hostPssKb` | {'int': 7262} |
| `kind` | {'str': 7262} |
| `memAvailableKb` | {'int': 7262} |
| `memTotalKb` | {'int': 7262} |
| `otherPssKb` | {'int': 7262} |
| `processes` | {'int': 7262} |
| `pssFallbackProcesses` | {'int': 7262} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7262} |
| `boundedLogPssKb` | {'int': 7262} |
| `boxNodeOtherPssKb` | {'int': 7262} |
| `cookiePersistPssKb` | {'int': 7262} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7262} |
| `execDaemonWindowProcesses` | {'int': 7262} |
| `execDaemonWindowPssKb` | {'int': 7262} |
| `kind` | {'str': 7262} |
| `playwrightServerPssKb` | {'int': 7262} |
| `playwrightWorkerPssKb` | {'int': 7262} |
| `sandHostPssKb` | {'int': 7262} |
| `sessionSyncPssKb` | {'int': 7262} |
| `supervisorPssKb` | {'int': 7262} |
| `uaGovernorPssKb` | {'int': 7262} |
| `unrecognizedNodeProcesses` | {'int': 7262} |
| `unrecognizedNodePssKb` | {'int': 7262} |
| `webBotAuthPssKb` | {'int': 7262} |
| `windowRouterPssKb` | {'int': 7262} |
| `xfcePanelPssKb` | {'int': 7262} |
| `xvfbPssKb` | {'int': 7262} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1606} |
| `kind` | {'str': 1606} |
| `source` | {'str': 1606} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7262 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
