# sandbox_telemetry_parse — 2026-12-18 11:53:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5776645 lines=12526
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5634 |
| `process_role_sample` | 5634 |
| `store_fuse_start` | 1248 |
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
| `chromeBrowserPssKb` | {'int': 5634} |
| `chromeGpuPssKb` | {'int': 5634} |
| `chromeOtherPssKb` | {'int': 5634} |
| `chromeProcesses` | {'int': 5634} |
| `chromeProfiles` | {'int': 5634} |
| `chromeRendererMaxPssKb` | {'int': 5634} |
| `chromeRendererPssKb` | {'int': 5634} |
| `chromeRenderers` | {'int': 5634} |
| `chromeTabs` | {'int': 5634} |
| `chromeTabsProbedProfiles` | {'int': 5634} |
| `chromeUtilityPssKb` | {'int': 5634} |
| `desktopPssKb` | {'int': 5634} |
| `hostPssKb` | {'int': 5634} |
| `kind` | {'str': 5634} |
| `memAvailableKb` | {'int': 5634} |
| `memTotalKb` | {'int': 5634} |
| `otherPssKb` | {'int': 5634} |
| `processes` | {'int': 5634} |
| `pssFallbackProcesses` | {'int': 5634} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5634} |
| `boundedLogPssKb` | {'int': 5634} |
| `boxNodeOtherPssKb` | {'int': 5634} |
| `cookiePersistPssKb` | {'int': 5634} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5634} |
| `execDaemonWindowProcesses` | {'int': 5634} |
| `execDaemonWindowPssKb` | {'int': 5634} |
| `kind` | {'str': 5634} |
| `playwrightServerPssKb` | {'int': 5634} |
| `playwrightWorkerPssKb` | {'int': 5634} |
| `sandHostPssKb` | {'int': 5634} |
| `sessionSyncPssKb` | {'int': 5634} |
| `supervisorPssKb` | {'int': 5634} |
| `uaGovernorPssKb` | {'int': 5634} |
| `unrecognizedNodeProcesses` | {'int': 5634} |
| `unrecognizedNodePssKb` | {'int': 5634} |
| `webBotAuthPssKb` | {'int': 5634} |
| `windowRouterPssKb` | {'int': 5634} |
| `xfcePanelPssKb` | {'int': 5634} |
| `xvfbPssKb` | {'int': 5634} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1248} |
| `kind` | {'str': 1248} |
| `source` | {'str': 1248} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5634 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
