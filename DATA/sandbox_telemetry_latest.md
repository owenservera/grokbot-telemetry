# sandbox_telemetry_parse — 2026-12-17 14:54:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4850341 lines=10534
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4729 |
| `process_role_sample` | 4729 |
| `store_fuse_start` | 1066 |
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
| `chromeBrowserPssKb` | {'int': 4729} |
| `chromeGpuPssKb` | {'int': 4729} |
| `chromeOtherPssKb` | {'int': 4729} |
| `chromeProcesses` | {'int': 4729} |
| `chromeProfiles` | {'int': 4729} |
| `chromeRendererMaxPssKb` | {'int': 4729} |
| `chromeRendererPssKb` | {'int': 4729} |
| `chromeRenderers` | {'int': 4729} |
| `chromeTabs` | {'int': 4729} |
| `chromeTabsProbedProfiles` | {'int': 4729} |
| `chromeUtilityPssKb` | {'int': 4729} |
| `desktopPssKb` | {'int': 4729} |
| `hostPssKb` | {'int': 4729} |
| `kind` | {'str': 4729} |
| `memAvailableKb` | {'int': 4729} |
| `memTotalKb` | {'int': 4729} |
| `otherPssKb` | {'int': 4729} |
| `processes` | {'int': 4729} |
| `pssFallbackProcesses` | {'int': 4729} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4729} |
| `boundedLogPssKb` | {'int': 4729} |
| `boxNodeOtherPssKb` | {'int': 4729} |
| `cookiePersistPssKb` | {'int': 4729} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4729} |
| `execDaemonWindowProcesses` | {'int': 4729} |
| `execDaemonWindowPssKb` | {'int': 4729} |
| `kind` | {'str': 4729} |
| `playwrightServerPssKb` | {'int': 4729} |
| `playwrightWorkerPssKb` | {'int': 4729} |
| `sandHostPssKb` | {'int': 4729} |
| `sessionSyncPssKb` | {'int': 4729} |
| `supervisorPssKb` | {'int': 4729} |
| `uaGovernorPssKb` | {'int': 4729} |
| `unrecognizedNodeProcesses` | {'int': 4729} |
| `unrecognizedNodePssKb` | {'int': 4729} |
| `webBotAuthPssKb` | {'int': 4729} |
| `windowRouterPssKb` | {'int': 4729} |
| `xfcePanelPssKb` | {'int': 4729} |
| `xvfbPssKb` | {'int': 4729} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1066} |
| `kind` | {'str': 1066} |
| `source` | {'str': 1066} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4729 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
