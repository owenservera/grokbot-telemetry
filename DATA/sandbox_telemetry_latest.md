# sandbox_telemetry_parse — 2026-12-18 04:11:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5434798 lines=11792
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5299 |
| `process_role_sample` | 5299 |
| `store_fuse_start` | 1184 |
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
| `chromeBrowserPssKb` | {'int': 5299} |
| `chromeGpuPssKb` | {'int': 5299} |
| `chromeOtherPssKb` | {'int': 5299} |
| `chromeProcesses` | {'int': 5299} |
| `chromeProfiles` | {'int': 5299} |
| `chromeRendererMaxPssKb` | {'int': 5299} |
| `chromeRendererPssKb` | {'int': 5299} |
| `chromeRenderers` | {'int': 5299} |
| `chromeTabs` | {'int': 5299} |
| `chromeTabsProbedProfiles` | {'int': 5299} |
| `chromeUtilityPssKb` | {'int': 5299} |
| `desktopPssKb` | {'int': 5299} |
| `hostPssKb` | {'int': 5299} |
| `kind` | {'str': 5299} |
| `memAvailableKb` | {'int': 5299} |
| `memTotalKb` | {'int': 5299} |
| `otherPssKb` | {'int': 5299} |
| `processes` | {'int': 5299} |
| `pssFallbackProcesses` | {'int': 5299} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5299} |
| `boundedLogPssKb` | {'int': 5299} |
| `boxNodeOtherPssKb` | {'int': 5299} |
| `cookiePersistPssKb` | {'int': 5299} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5299} |
| `execDaemonWindowProcesses` | {'int': 5299} |
| `execDaemonWindowPssKb` | {'int': 5299} |
| `kind` | {'str': 5299} |
| `playwrightServerPssKb` | {'int': 5299} |
| `playwrightWorkerPssKb` | {'int': 5299} |
| `sandHostPssKb` | {'int': 5299} |
| `sessionSyncPssKb` | {'int': 5299} |
| `supervisorPssKb` | {'int': 5299} |
| `uaGovernorPssKb` | {'int': 5299} |
| `unrecognizedNodeProcesses` | {'int': 5299} |
| `unrecognizedNodePssKb` | {'int': 5299} |
| `webBotAuthPssKb` | {'int': 5299} |
| `windowRouterPssKb` | {'int': 5299} |
| `xfcePanelPssKb` | {'int': 5299} |
| `xvfbPssKb` | {'int': 5299} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1184} |
| `kind` | {'str': 1184} |
| `source` | {'str': 1184} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5299 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
