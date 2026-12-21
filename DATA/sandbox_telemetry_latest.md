# sandbox_telemetry_parse — 2026-12-21 22:29:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6979987 lines=15132
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6811 |
| `process_role_sample` | 6811 |
| `store_fuse_start` | 1498 |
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
| `chromeBrowserPssKb` | {'int': 6811} |
| `chromeGpuPssKb` | {'int': 6811} |
| `chromeOtherPssKb` | {'int': 6811} |
| `chromeProcesses` | {'int': 6811} |
| `chromeProfiles` | {'int': 6811} |
| `chromeRendererMaxPssKb` | {'int': 6811} |
| `chromeRendererPssKb` | {'int': 6811} |
| `chromeRenderers` | {'int': 6811} |
| `chromeTabs` | {'int': 6811} |
| `chromeTabsProbedProfiles` | {'int': 6811} |
| `chromeUtilityPssKb` | {'int': 6811} |
| `desktopPssKb` | {'int': 6811} |
| `hostPssKb` | {'int': 6811} |
| `kind` | {'str': 6811} |
| `memAvailableKb` | {'int': 6811} |
| `memTotalKb` | {'int': 6811} |
| `otherPssKb` | {'int': 6811} |
| `processes` | {'int': 6811} |
| `pssFallbackProcesses` | {'int': 6811} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6811} |
| `boundedLogPssKb` | {'int': 6811} |
| `boxNodeOtherPssKb` | {'int': 6811} |
| `cookiePersistPssKb` | {'int': 6811} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6811} |
| `execDaemonWindowProcesses` | {'int': 6811} |
| `execDaemonWindowPssKb` | {'int': 6811} |
| `kind` | {'str': 6811} |
| `playwrightServerPssKb` | {'int': 6811} |
| `playwrightWorkerPssKb` | {'int': 6811} |
| `sandHostPssKb` | {'int': 6811} |
| `sessionSyncPssKb` | {'int': 6811} |
| `supervisorPssKb` | {'int': 6811} |
| `uaGovernorPssKb` | {'int': 6811} |
| `unrecognizedNodeProcesses` | {'int': 6811} |
| `unrecognizedNodePssKb` | {'int': 6811} |
| `webBotAuthPssKb` | {'int': 6811} |
| `windowRouterPssKb` | {'int': 6811} |
| `xfcePanelPssKb` | {'int': 6811} |
| `xvfbPssKb` | {'int': 6811} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1498} |
| `kind` | {'str': 1498} |
| `source` | {'str': 1498} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6811 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
