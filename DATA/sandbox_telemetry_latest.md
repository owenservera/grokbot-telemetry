# sandbox_telemetry_parse — 2026-12-14 15:57:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1710833 lines=3777
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1671 |
| `process_role_sample` | 1671 |
| `store_fuse_start` | 427 |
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
| `chromeBrowserPssKb` | {'int': 1671} |
| `chromeGpuPssKb` | {'int': 1671} |
| `chromeOtherPssKb` | {'int': 1671} |
| `chromeProcesses` | {'int': 1671} |
| `chromeProfiles` | {'int': 1671} |
| `chromeRendererMaxPssKb` | {'int': 1671} |
| `chromeRendererPssKb` | {'int': 1671} |
| `chromeRenderers` | {'int': 1671} |
| `chromeTabs` | {'int': 1671} |
| `chromeTabsProbedProfiles` | {'int': 1671} |
| `chromeUtilityPssKb` | {'int': 1671} |
| `desktopPssKb` | {'int': 1671} |
| `hostPssKb` | {'int': 1671} |
| `kind` | {'str': 1671} |
| `memAvailableKb` | {'int': 1671} |
| `memTotalKb` | {'int': 1671} |
| `otherPssKb` | {'int': 1671} |
| `processes` | {'int': 1671} |
| `pssFallbackProcesses` | {'int': 1671} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1671} |
| `boundedLogPssKb` | {'int': 1671} |
| `boxNodeOtherPssKb` | {'int': 1671} |
| `cookiePersistPssKb` | {'int': 1671} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1671} |
| `execDaemonWindowProcesses` | {'int': 1671} |
| `execDaemonWindowPssKb` | {'int': 1671} |
| `kind` | {'str': 1671} |
| `playwrightServerPssKb` | {'int': 1671} |
| `playwrightWorkerPssKb` | {'int': 1671} |
| `sandHostPssKb` | {'int': 1671} |
| `sessionSyncPssKb` | {'int': 1671} |
| `supervisorPssKb` | {'int': 1671} |
| `uaGovernorPssKb` | {'int': 1671} |
| `unrecognizedNodeProcesses` | {'int': 1671} |
| `unrecognizedNodePssKb` | {'int': 1671} |
| `webBotAuthPssKb` | {'int': 1671} |
| `windowRouterPssKb` | {'int': 1671} |
| `xfcePanelPssKb` | {'int': 1671} |
| `xvfbPssKb` | {'int': 1671} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 427} |
| `kind` | {'str': 427} |
| `source` | {'str': 427} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1671 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
