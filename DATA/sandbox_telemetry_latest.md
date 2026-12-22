# sandbox_telemetry_parse — 2026-12-22 15:23:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7670744 lines=16640
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7484 |
| `process_role_sample` | 7484 |
| `store_fuse_start` | 1660 |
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
| `chromeBrowserPssKb` | {'int': 7484} |
| `chromeGpuPssKb` | {'int': 7484} |
| `chromeOtherPssKb` | {'int': 7484} |
| `chromeProcesses` | {'int': 7484} |
| `chromeProfiles` | {'int': 7484} |
| `chromeRendererMaxPssKb` | {'int': 7484} |
| `chromeRendererPssKb` | {'int': 7484} |
| `chromeRenderers` | {'int': 7484} |
| `chromeTabs` | {'int': 7484} |
| `chromeTabsProbedProfiles` | {'int': 7484} |
| `chromeUtilityPssKb` | {'int': 7484} |
| `desktopPssKb` | {'int': 7484} |
| `hostPssKb` | {'int': 7484} |
| `kind` | {'str': 7484} |
| `memAvailableKb` | {'int': 7484} |
| `memTotalKb` | {'int': 7484} |
| `otherPssKb` | {'int': 7484} |
| `processes` | {'int': 7484} |
| `pssFallbackProcesses` | {'int': 7484} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7484} |
| `boundedLogPssKb` | {'int': 7484} |
| `boxNodeOtherPssKb` | {'int': 7484} |
| `cookiePersistPssKb` | {'int': 7484} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7484} |
| `execDaemonWindowProcesses` | {'int': 7484} |
| `execDaemonWindowPssKb` | {'int': 7484} |
| `kind` | {'str': 7484} |
| `playwrightServerPssKb` | {'int': 7484} |
| `playwrightWorkerPssKb` | {'int': 7484} |
| `sandHostPssKb` | {'int': 7484} |
| `sessionSyncPssKb` | {'int': 7484} |
| `supervisorPssKb` | {'int': 7484} |
| `uaGovernorPssKb` | {'int': 7484} |
| `unrecognizedNodeProcesses` | {'int': 7484} |
| `unrecognizedNodePssKb` | {'int': 7484} |
| `webBotAuthPssKb` | {'int': 7484} |
| `windowRouterPssKb` | {'int': 7484} |
| `xfcePanelPssKb` | {'int': 7484} |
| `xvfbPssKb` | {'int': 7484} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1660} |
| `kind` | {'str': 1660} |
| `source` | {'str': 1660} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7484 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
