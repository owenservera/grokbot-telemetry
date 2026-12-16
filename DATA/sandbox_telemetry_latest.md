# sandbox_telemetry_parse — 2026-12-16 16:47:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3823603 lines=8338
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3728 |
| `process_role_sample` | 3728 |
| `store_fuse_start` | 872 |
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
| `chromeBrowserPssKb` | {'int': 3728} |
| `chromeGpuPssKb` | {'int': 3728} |
| `chromeOtherPssKb` | {'int': 3728} |
| `chromeProcesses` | {'int': 3728} |
| `chromeProfiles` | {'int': 3728} |
| `chromeRendererMaxPssKb` | {'int': 3728} |
| `chromeRendererPssKb` | {'int': 3728} |
| `chromeRenderers` | {'int': 3728} |
| `chromeTabs` | {'int': 3728} |
| `chromeTabsProbedProfiles` | {'int': 3728} |
| `chromeUtilityPssKb` | {'int': 3728} |
| `desktopPssKb` | {'int': 3728} |
| `hostPssKb` | {'int': 3728} |
| `kind` | {'str': 3728} |
| `memAvailableKb` | {'int': 3728} |
| `memTotalKb` | {'int': 3728} |
| `otherPssKb` | {'int': 3728} |
| `processes` | {'int': 3728} |
| `pssFallbackProcesses` | {'int': 3728} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3728} |
| `boundedLogPssKb` | {'int': 3728} |
| `boxNodeOtherPssKb` | {'int': 3728} |
| `cookiePersistPssKb` | {'int': 3728} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3728} |
| `execDaemonWindowProcesses` | {'int': 3728} |
| `execDaemonWindowPssKb` | {'int': 3728} |
| `kind` | {'str': 3728} |
| `playwrightServerPssKb` | {'int': 3728} |
| `playwrightWorkerPssKb` | {'int': 3728} |
| `sandHostPssKb` | {'int': 3728} |
| `sessionSyncPssKb` | {'int': 3728} |
| `supervisorPssKb` | {'int': 3728} |
| `uaGovernorPssKb` | {'int': 3728} |
| `unrecognizedNodeProcesses` | {'int': 3728} |
| `unrecognizedNodePssKb` | {'int': 3728} |
| `webBotAuthPssKb` | {'int': 3728} |
| `windowRouterPssKb` | {'int': 3728} |
| `xfcePanelPssKb` | {'int': 3728} |
| `xvfbPssKb` | {'int': 3728} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 872} |
| `kind` | {'str': 872} |
| `source` | {'str': 872} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3728 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
