# sandbox_telemetry_parse — 2026-12-21 23:36:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7032179 lines=15246
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6862 |
| `process_role_sample` | 6862 |
| `store_fuse_start` | 1510 |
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
| `chromeBrowserPssKb` | {'int': 6862} |
| `chromeGpuPssKb` | {'int': 6862} |
| `chromeOtherPssKb` | {'int': 6862} |
| `chromeProcesses` | {'int': 6862} |
| `chromeProfiles` | {'int': 6862} |
| `chromeRendererMaxPssKb` | {'int': 6862} |
| `chromeRendererPssKb` | {'int': 6862} |
| `chromeRenderers` | {'int': 6862} |
| `chromeTabs` | {'int': 6862} |
| `chromeTabsProbedProfiles` | {'int': 6862} |
| `chromeUtilityPssKb` | {'int': 6862} |
| `desktopPssKb` | {'int': 6862} |
| `hostPssKb` | {'int': 6862} |
| `kind` | {'str': 6862} |
| `memAvailableKb` | {'int': 6862} |
| `memTotalKb` | {'int': 6862} |
| `otherPssKb` | {'int': 6862} |
| `processes` | {'int': 6862} |
| `pssFallbackProcesses` | {'int': 6862} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6862} |
| `boundedLogPssKb` | {'int': 6862} |
| `boxNodeOtherPssKb` | {'int': 6862} |
| `cookiePersistPssKb` | {'int': 6862} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6862} |
| `execDaemonWindowProcesses` | {'int': 6862} |
| `execDaemonWindowPssKb` | {'int': 6862} |
| `kind` | {'str': 6862} |
| `playwrightServerPssKb` | {'int': 6862} |
| `playwrightWorkerPssKb` | {'int': 6862} |
| `sandHostPssKb` | {'int': 6862} |
| `sessionSyncPssKb` | {'int': 6862} |
| `supervisorPssKb` | {'int': 6862} |
| `uaGovernorPssKb` | {'int': 6862} |
| `unrecognizedNodeProcesses` | {'int': 6862} |
| `unrecognizedNodePssKb` | {'int': 6862} |
| `webBotAuthPssKb` | {'int': 6862} |
| `windowRouterPssKb` | {'int': 6862} |
| `xfcePanelPssKb` | {'int': 6862} |
| `xvfbPssKb` | {'int': 6862} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1510} |
| `kind` | {'str': 1510} |
| `source` | {'str': 1510} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6862 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
