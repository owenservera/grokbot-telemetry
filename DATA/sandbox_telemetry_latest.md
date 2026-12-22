# sandbox_telemetry_parse — 2026-12-23 00:05:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8015954 lines=17396
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7819 |
| `process_role_sample` | 7819 |
| `store_fuse_start` | 1746 |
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
| `chromeBrowserPssKb` | {'int': 7819} |
| `chromeGpuPssKb` | {'int': 7819} |
| `chromeOtherPssKb` | {'int': 7819} |
| `chromeProcesses` | {'int': 7819} |
| `chromeProfiles` | {'int': 7819} |
| `chromeRendererMaxPssKb` | {'int': 7819} |
| `chromeRendererPssKb` | {'int': 7819} |
| `chromeRenderers` | {'int': 7819} |
| `chromeTabs` | {'int': 7819} |
| `chromeTabsProbedProfiles` | {'int': 7819} |
| `chromeUtilityPssKb` | {'int': 7819} |
| `desktopPssKb` | {'int': 7819} |
| `hostPssKb` | {'int': 7819} |
| `kind` | {'str': 7819} |
| `memAvailableKb` | {'int': 7819} |
| `memTotalKb` | {'int': 7819} |
| `otherPssKb` | {'int': 7819} |
| `processes` | {'int': 7819} |
| `pssFallbackProcesses` | {'int': 7819} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7819} |
| `boundedLogPssKb` | {'int': 7819} |
| `boxNodeOtherPssKb` | {'int': 7819} |
| `cookiePersistPssKb` | {'int': 7819} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7819} |
| `execDaemonWindowProcesses` | {'int': 7819} |
| `execDaemonWindowPssKb` | {'int': 7819} |
| `kind` | {'str': 7819} |
| `playwrightServerPssKb` | {'int': 7819} |
| `playwrightWorkerPssKb` | {'int': 7819} |
| `sandHostPssKb` | {'int': 7819} |
| `sessionSyncPssKb` | {'int': 7819} |
| `supervisorPssKb` | {'int': 7819} |
| `uaGovernorPssKb` | {'int': 7819} |
| `unrecognizedNodeProcesses` | {'int': 7819} |
| `unrecognizedNodePssKb` | {'int': 7819} |
| `webBotAuthPssKb` | {'int': 7819} |
| `windowRouterPssKb` | {'int': 7819} |
| `xfcePanelPssKb` | {'int': 7819} |
| `xvfbPssKb` | {'int': 7819} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1746} |
| `kind` | {'str': 1746} |
| `source` | {'str': 1746} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7819 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
