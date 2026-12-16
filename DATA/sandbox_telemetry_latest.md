# sandbox_telemetry_parse — 2026-12-16 05:34:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3327522 lines=7282
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3244 |
| `process_role_sample` | 3244 |
| `store_fuse_start` | 784 |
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
| `chromeBrowserPssKb` | {'int': 3244} |
| `chromeGpuPssKb` | {'int': 3244} |
| `chromeOtherPssKb` | {'int': 3244} |
| `chromeProcesses` | {'int': 3244} |
| `chromeProfiles` | {'int': 3244} |
| `chromeRendererMaxPssKb` | {'int': 3244} |
| `chromeRendererPssKb` | {'int': 3244} |
| `chromeRenderers` | {'int': 3244} |
| `chromeTabs` | {'int': 3244} |
| `chromeTabsProbedProfiles` | {'int': 3244} |
| `chromeUtilityPssKb` | {'int': 3244} |
| `desktopPssKb` | {'int': 3244} |
| `hostPssKb` | {'int': 3244} |
| `kind` | {'str': 3244} |
| `memAvailableKb` | {'int': 3244} |
| `memTotalKb` | {'int': 3244} |
| `otherPssKb` | {'int': 3244} |
| `processes` | {'int': 3244} |
| `pssFallbackProcesses` | {'int': 3244} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3244} |
| `boundedLogPssKb` | {'int': 3244} |
| `boxNodeOtherPssKb` | {'int': 3244} |
| `cookiePersistPssKb` | {'int': 3244} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3244} |
| `execDaemonWindowProcesses` | {'int': 3244} |
| `execDaemonWindowPssKb` | {'int': 3244} |
| `kind` | {'str': 3244} |
| `playwrightServerPssKb` | {'int': 3244} |
| `playwrightWorkerPssKb` | {'int': 3244} |
| `sandHostPssKb` | {'int': 3244} |
| `sessionSyncPssKb` | {'int': 3244} |
| `supervisorPssKb` | {'int': 3244} |
| `uaGovernorPssKb` | {'int': 3244} |
| `unrecognizedNodeProcesses` | {'int': 3244} |
| `unrecognizedNodePssKb` | {'int': 3244} |
| `webBotAuthPssKb` | {'int': 3244} |
| `windowRouterPssKb` | {'int': 3244} |
| `xfcePanelPssKb` | {'int': 3244} |
| `xvfbPssKb` | {'int': 3244} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 784} |
| `kind` | {'str': 784} |
| `source` | {'str': 784} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3244 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
