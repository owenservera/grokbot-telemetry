# sandbox_telemetry_parse — 2026-12-23 04:00:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8182248 lines=17753
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7981 |
| `process_role_sample` | 7981 |
| `store_fuse_start` | 1779 |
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
| `chromeBrowserPssKb` | {'int': 7981} |
| `chromeGpuPssKb` | {'int': 7981} |
| `chromeOtherPssKb` | {'int': 7981} |
| `chromeProcesses` | {'int': 7981} |
| `chromeProfiles` | {'int': 7981} |
| `chromeRendererMaxPssKb` | {'int': 7981} |
| `chromeRendererPssKb` | {'int': 7981} |
| `chromeRenderers` | {'int': 7981} |
| `chromeTabs` | {'int': 7981} |
| `chromeTabsProbedProfiles` | {'int': 7981} |
| `chromeUtilityPssKb` | {'int': 7981} |
| `desktopPssKb` | {'int': 7981} |
| `hostPssKb` | {'int': 7981} |
| `kind` | {'str': 7981} |
| `memAvailableKb` | {'int': 7981} |
| `memTotalKb` | {'int': 7981} |
| `otherPssKb` | {'int': 7981} |
| `processes` | {'int': 7981} |
| `pssFallbackProcesses` | {'int': 7981} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7981} |
| `boundedLogPssKb` | {'int': 7981} |
| `boxNodeOtherPssKb` | {'int': 7981} |
| `cookiePersistPssKb` | {'int': 7981} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7981} |
| `execDaemonWindowProcesses` | {'int': 7981} |
| `execDaemonWindowPssKb` | {'int': 7981} |
| `kind` | {'str': 7981} |
| `playwrightServerPssKb` | {'int': 7981} |
| `playwrightWorkerPssKb` | {'int': 7981} |
| `sandHostPssKb` | {'int': 7981} |
| `sessionSyncPssKb` | {'int': 7981} |
| `supervisorPssKb` | {'int': 7981} |
| `uaGovernorPssKb` | {'int': 7981} |
| `unrecognizedNodeProcesses` | {'int': 7981} |
| `unrecognizedNodePssKb` | {'int': 7981} |
| `webBotAuthPssKb` | {'int': 7981} |
| `windowRouterPssKb` | {'int': 7981} |
| `xfcePanelPssKb` | {'int': 7981} |
| `xvfbPssKb` | {'int': 7981} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1779} |
| `kind` | {'str': 1779} |
| `source` | {'str': 1779} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7981 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
