# sandbox_telemetry_parse — 2026-12-18 08:14:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5613428 lines=12177
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5474 |
| `process_role_sample` | 5474 |
| `store_fuse_start` | 1219 |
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
| `chromeBrowserPssKb` | {'int': 5474} |
| `chromeGpuPssKb` | {'int': 5474} |
| `chromeOtherPssKb` | {'int': 5474} |
| `chromeProcesses` | {'int': 5474} |
| `chromeProfiles` | {'int': 5474} |
| `chromeRendererMaxPssKb` | {'int': 5474} |
| `chromeRendererPssKb` | {'int': 5474} |
| `chromeRenderers` | {'int': 5474} |
| `chromeTabs` | {'int': 5474} |
| `chromeTabsProbedProfiles` | {'int': 5474} |
| `chromeUtilityPssKb` | {'int': 5474} |
| `desktopPssKb` | {'int': 5474} |
| `hostPssKb` | {'int': 5474} |
| `kind` | {'str': 5474} |
| `memAvailableKb` | {'int': 5474} |
| `memTotalKb` | {'int': 5474} |
| `otherPssKb` | {'int': 5474} |
| `processes` | {'int': 5474} |
| `pssFallbackProcesses` | {'int': 5474} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5474} |
| `boundedLogPssKb` | {'int': 5474} |
| `boxNodeOtherPssKb` | {'int': 5474} |
| `cookiePersistPssKb` | {'int': 5474} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5474} |
| `execDaemonWindowProcesses` | {'int': 5474} |
| `execDaemonWindowPssKb` | {'int': 5474} |
| `kind` | {'str': 5474} |
| `playwrightServerPssKb` | {'int': 5474} |
| `playwrightWorkerPssKb` | {'int': 5474} |
| `sandHostPssKb` | {'int': 5474} |
| `sessionSyncPssKb` | {'int': 5474} |
| `supervisorPssKb` | {'int': 5474} |
| `uaGovernorPssKb` | {'int': 5474} |
| `unrecognizedNodeProcesses` | {'int': 5474} |
| `unrecognizedNodePssKb` | {'int': 5474} |
| `webBotAuthPssKb` | {'int': 5474} |
| `windowRouterPssKb` | {'int': 5474} |
| `xfcePanelPssKb` | {'int': 5474} |
| `xvfbPssKb` | {'int': 5474} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1219} |
| `kind` | {'str': 1219} |
| `source` | {'str': 1219} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5474 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
