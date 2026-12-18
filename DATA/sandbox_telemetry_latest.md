# sandbox_telemetry_parse — 2026-12-18 12:27:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5799291 lines=12577
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5656 |
| `process_role_sample` | 5656 |
| `store_fuse_start` | 1255 |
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
| `chromeBrowserPssKb` | {'int': 5656} |
| `chromeGpuPssKb` | {'int': 5656} |
| `chromeOtherPssKb` | {'int': 5656} |
| `chromeProcesses` | {'int': 5656} |
| `chromeProfiles` | {'int': 5656} |
| `chromeRendererMaxPssKb` | {'int': 5656} |
| `chromeRendererPssKb` | {'int': 5656} |
| `chromeRenderers` | {'int': 5656} |
| `chromeTabs` | {'int': 5656} |
| `chromeTabsProbedProfiles` | {'int': 5656} |
| `chromeUtilityPssKb` | {'int': 5656} |
| `desktopPssKb` | {'int': 5656} |
| `hostPssKb` | {'int': 5656} |
| `kind` | {'str': 5656} |
| `memAvailableKb` | {'int': 5656} |
| `memTotalKb` | {'int': 5656} |
| `otherPssKb` | {'int': 5656} |
| `processes` | {'int': 5656} |
| `pssFallbackProcesses` | {'int': 5656} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5656} |
| `boundedLogPssKb` | {'int': 5656} |
| `boxNodeOtherPssKb` | {'int': 5656} |
| `cookiePersistPssKb` | {'int': 5656} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5656} |
| `execDaemonWindowProcesses` | {'int': 5656} |
| `execDaemonWindowPssKb` | {'int': 5656} |
| `kind` | {'str': 5656} |
| `playwrightServerPssKb` | {'int': 5656} |
| `playwrightWorkerPssKb` | {'int': 5656} |
| `sandHostPssKb` | {'int': 5656} |
| `sessionSyncPssKb` | {'int': 5656} |
| `supervisorPssKb` | {'int': 5656} |
| `uaGovernorPssKb` | {'int': 5656} |
| `unrecognizedNodeProcesses` | {'int': 5656} |
| `unrecognizedNodePssKb` | {'int': 5656} |
| `webBotAuthPssKb` | {'int': 5656} |
| `windowRouterPssKb` | {'int': 5656} |
| `xfcePanelPssKb` | {'int': 5656} |
| `xvfbPssKb` | {'int': 5656} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1255} |
| `kind` | {'str': 1255} |
| `source` | {'str': 1255} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5656 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
