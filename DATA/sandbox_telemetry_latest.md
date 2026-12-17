# sandbox_telemetry_parse — 2026-12-17 23:47:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5243730 lines=11383
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5112 |
| `process_role_sample` | 5112 |
| `store_fuse_start` | 1149 |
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
| `chromeBrowserPssKb` | {'int': 5112} |
| `chromeGpuPssKb` | {'int': 5112} |
| `chromeOtherPssKb` | {'int': 5112} |
| `chromeProcesses` | {'int': 5112} |
| `chromeProfiles` | {'int': 5112} |
| `chromeRendererMaxPssKb` | {'int': 5112} |
| `chromeRendererPssKb` | {'int': 5112} |
| `chromeRenderers` | {'int': 5112} |
| `chromeTabs` | {'int': 5112} |
| `chromeTabsProbedProfiles` | {'int': 5112} |
| `chromeUtilityPssKb` | {'int': 5112} |
| `desktopPssKb` | {'int': 5112} |
| `hostPssKb` | {'int': 5112} |
| `kind` | {'str': 5112} |
| `memAvailableKb` | {'int': 5112} |
| `memTotalKb` | {'int': 5112} |
| `otherPssKb` | {'int': 5112} |
| `processes` | {'int': 5112} |
| `pssFallbackProcesses` | {'int': 5112} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5112} |
| `boundedLogPssKb` | {'int': 5112} |
| `boxNodeOtherPssKb` | {'int': 5112} |
| `cookiePersistPssKb` | {'int': 5112} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5112} |
| `execDaemonWindowProcesses` | {'int': 5112} |
| `execDaemonWindowPssKb` | {'int': 5112} |
| `kind` | {'str': 5112} |
| `playwrightServerPssKb` | {'int': 5112} |
| `playwrightWorkerPssKb` | {'int': 5112} |
| `sandHostPssKb` | {'int': 5112} |
| `sessionSyncPssKb` | {'int': 5112} |
| `supervisorPssKb` | {'int': 5112} |
| `uaGovernorPssKb` | {'int': 5112} |
| `unrecognizedNodeProcesses` | {'int': 5112} |
| `unrecognizedNodePssKb` | {'int': 5112} |
| `webBotAuthPssKb` | {'int': 5112} |
| `windowRouterPssKb` | {'int': 5112} |
| `xfcePanelPssKb` | {'int': 5112} |
| `xvfbPssKb` | {'int': 5112} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1149} |
| `kind` | {'str': 1149} |
| `source` | {'str': 1149} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5112 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
