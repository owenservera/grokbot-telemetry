# sandbox_telemetry_parse — 2026-12-21 15:19:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6661990 lines=14454
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6499 |
| `process_role_sample` | 6499 |
| `store_fuse_start` | 1444 |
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
| `chromeBrowserPssKb` | {'int': 6499} |
| `chromeGpuPssKb` | {'int': 6499} |
| `chromeOtherPssKb` | {'int': 6499} |
| `chromeProcesses` | {'int': 6499} |
| `chromeProfiles` | {'int': 6499} |
| `chromeRendererMaxPssKb` | {'int': 6499} |
| `chromeRendererPssKb` | {'int': 6499} |
| `chromeRenderers` | {'int': 6499} |
| `chromeTabs` | {'int': 6499} |
| `chromeTabsProbedProfiles` | {'int': 6499} |
| `chromeUtilityPssKb` | {'int': 6499} |
| `desktopPssKb` | {'int': 6499} |
| `hostPssKb` | {'int': 6499} |
| `kind` | {'str': 6499} |
| `memAvailableKb` | {'int': 6499} |
| `memTotalKb` | {'int': 6499} |
| `otherPssKb` | {'int': 6499} |
| `processes` | {'int': 6499} |
| `pssFallbackProcesses` | {'int': 6499} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6499} |
| `boundedLogPssKb` | {'int': 6499} |
| `boxNodeOtherPssKb` | {'int': 6499} |
| `cookiePersistPssKb` | {'int': 6499} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6499} |
| `execDaemonWindowProcesses` | {'int': 6499} |
| `execDaemonWindowPssKb` | {'int': 6499} |
| `kind` | {'str': 6499} |
| `playwrightServerPssKb` | {'int': 6499} |
| `playwrightWorkerPssKb` | {'int': 6499} |
| `sandHostPssKb` | {'int': 6499} |
| `sessionSyncPssKb` | {'int': 6499} |
| `supervisorPssKb` | {'int': 6499} |
| `uaGovernorPssKb` | {'int': 6499} |
| `unrecognizedNodeProcesses` | {'int': 6499} |
| `unrecognizedNodePssKb` | {'int': 6499} |
| `webBotAuthPssKb` | {'int': 6499} |
| `windowRouterPssKb` | {'int': 6499} |
| `xfcePanelPssKb` | {'int': 6499} |
| `xvfbPssKb` | {'int': 6499} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1444} |
| `kind` | {'str': 1444} |
| `source` | {'str': 1444} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6499 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
