# sandbox_telemetry_parse — 2026-12-21 16:11:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6695703 lines=14527
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6532 |
| `process_role_sample` | 6532 |
| `store_fuse_start` | 1451 |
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
| `chromeBrowserPssKb` | {'int': 6532} |
| `chromeGpuPssKb` | {'int': 6532} |
| `chromeOtherPssKb` | {'int': 6532} |
| `chromeProcesses` | {'int': 6532} |
| `chromeProfiles` | {'int': 6532} |
| `chromeRendererMaxPssKb` | {'int': 6532} |
| `chromeRendererPssKb` | {'int': 6532} |
| `chromeRenderers` | {'int': 6532} |
| `chromeTabs` | {'int': 6532} |
| `chromeTabsProbedProfiles` | {'int': 6532} |
| `chromeUtilityPssKb` | {'int': 6532} |
| `desktopPssKb` | {'int': 6532} |
| `hostPssKb` | {'int': 6532} |
| `kind` | {'str': 6532} |
| `memAvailableKb` | {'int': 6532} |
| `memTotalKb` | {'int': 6532} |
| `otherPssKb` | {'int': 6532} |
| `processes` | {'int': 6532} |
| `pssFallbackProcesses` | {'int': 6532} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6532} |
| `boundedLogPssKb` | {'int': 6532} |
| `boxNodeOtherPssKb` | {'int': 6532} |
| `cookiePersistPssKb` | {'int': 6532} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6532} |
| `execDaemonWindowProcesses` | {'int': 6532} |
| `execDaemonWindowPssKb` | {'int': 6532} |
| `kind` | {'str': 6532} |
| `playwrightServerPssKb` | {'int': 6532} |
| `playwrightWorkerPssKb` | {'int': 6532} |
| `sandHostPssKb` | {'int': 6532} |
| `sessionSyncPssKb` | {'int': 6532} |
| `supervisorPssKb` | {'int': 6532} |
| `uaGovernorPssKb` | {'int': 6532} |
| `unrecognizedNodeProcesses` | {'int': 6532} |
| `unrecognizedNodePssKb` | {'int': 6532} |
| `webBotAuthPssKb` | {'int': 6532} |
| `windowRouterPssKb` | {'int': 6532} |
| `xfcePanelPssKb` | {'int': 6532} |
| `xvfbPssKb` | {'int': 6532} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1451} |
| `kind` | {'str': 1451} |
| `source` | {'str': 1451} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6532 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
