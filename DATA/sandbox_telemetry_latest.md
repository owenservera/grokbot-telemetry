# sandbox_telemetry_parse — 2026-12-17 23:12:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5212161 lines=11318
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5081 |
| `process_role_sample` | 5081 |
| `store_fuse_start` | 1146 |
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
| `chromeBrowserPssKb` | {'int': 5081} |
| `chromeGpuPssKb` | {'int': 5081} |
| `chromeOtherPssKb` | {'int': 5081} |
| `chromeProcesses` | {'int': 5081} |
| `chromeProfiles` | {'int': 5081} |
| `chromeRendererMaxPssKb` | {'int': 5081} |
| `chromeRendererPssKb` | {'int': 5081} |
| `chromeRenderers` | {'int': 5081} |
| `chromeTabs` | {'int': 5081} |
| `chromeTabsProbedProfiles` | {'int': 5081} |
| `chromeUtilityPssKb` | {'int': 5081} |
| `desktopPssKb` | {'int': 5081} |
| `hostPssKb` | {'int': 5081} |
| `kind` | {'str': 5081} |
| `memAvailableKb` | {'int': 5081} |
| `memTotalKb` | {'int': 5081} |
| `otherPssKb` | {'int': 5081} |
| `processes` | {'int': 5081} |
| `pssFallbackProcesses` | {'int': 5081} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5081} |
| `boundedLogPssKb` | {'int': 5081} |
| `boxNodeOtherPssKb` | {'int': 5081} |
| `cookiePersistPssKb` | {'int': 5081} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5081} |
| `execDaemonWindowProcesses` | {'int': 5081} |
| `execDaemonWindowPssKb` | {'int': 5081} |
| `kind` | {'str': 5081} |
| `playwrightServerPssKb` | {'int': 5081} |
| `playwrightWorkerPssKb` | {'int': 5081} |
| `sandHostPssKb` | {'int': 5081} |
| `sessionSyncPssKb` | {'int': 5081} |
| `supervisorPssKb` | {'int': 5081} |
| `uaGovernorPssKb` | {'int': 5081} |
| `unrecognizedNodeProcesses` | {'int': 5081} |
| `unrecognizedNodePssKb` | {'int': 5081} |
| `webBotAuthPssKb` | {'int': 5081} |
| `windowRouterPssKb` | {'int': 5081} |
| `xfcePanelPssKb` | {'int': 5081} |
| `xvfbPssKb` | {'int': 5081} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1146} |
| `kind` | {'str': 1146} |
| `source` | {'str': 1146} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5081 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
