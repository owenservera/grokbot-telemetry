# sandbox_telemetry_parse — 2026-12-17 16:43:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4932439 lines=10710
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4809 |
| `process_role_sample` | 4809 |
| `store_fuse_start` | 1082 |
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
| `chromeBrowserPssKb` | {'int': 4809} |
| `chromeGpuPssKb` | {'int': 4809} |
| `chromeOtherPssKb` | {'int': 4809} |
| `chromeProcesses` | {'int': 4809} |
| `chromeProfiles` | {'int': 4809} |
| `chromeRendererMaxPssKb` | {'int': 4809} |
| `chromeRendererPssKb` | {'int': 4809} |
| `chromeRenderers` | {'int': 4809} |
| `chromeTabs` | {'int': 4809} |
| `chromeTabsProbedProfiles` | {'int': 4809} |
| `chromeUtilityPssKb` | {'int': 4809} |
| `desktopPssKb` | {'int': 4809} |
| `hostPssKb` | {'int': 4809} |
| `kind` | {'str': 4809} |
| `memAvailableKb` | {'int': 4809} |
| `memTotalKb` | {'int': 4809} |
| `otherPssKb` | {'int': 4809} |
| `processes` | {'int': 4809} |
| `pssFallbackProcesses` | {'int': 4809} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4809} |
| `boundedLogPssKb` | {'int': 4809} |
| `boxNodeOtherPssKb` | {'int': 4809} |
| `cookiePersistPssKb` | {'int': 4809} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4809} |
| `execDaemonWindowProcesses` | {'int': 4809} |
| `execDaemonWindowPssKb` | {'int': 4809} |
| `kind` | {'str': 4809} |
| `playwrightServerPssKb` | {'int': 4809} |
| `playwrightWorkerPssKb` | {'int': 4809} |
| `sandHostPssKb` | {'int': 4809} |
| `sessionSyncPssKb` | {'int': 4809} |
| `supervisorPssKb` | {'int': 4809} |
| `uaGovernorPssKb` | {'int': 4809} |
| `unrecognizedNodeProcesses` | {'int': 4809} |
| `unrecognizedNodePssKb` | {'int': 4809} |
| `webBotAuthPssKb` | {'int': 4809} |
| `windowRouterPssKb` | {'int': 4809} |
| `xfcePanelPssKb` | {'int': 4809} |
| `xvfbPssKb` | {'int': 4809} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1082} |
| `kind` | {'str': 1082} |
| `source` | {'str': 1082} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4809 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
