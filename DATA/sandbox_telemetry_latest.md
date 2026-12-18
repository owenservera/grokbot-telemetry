# sandbox_telemetry_parse — 2026-12-18 12:12:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5789010 lines=12554
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5646 |
| `process_role_sample` | 5646 |
| `store_fuse_start` | 1252 |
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
| `chromeBrowserPssKb` | {'int': 5646} |
| `chromeGpuPssKb` | {'int': 5646} |
| `chromeOtherPssKb` | {'int': 5646} |
| `chromeProcesses` | {'int': 5646} |
| `chromeProfiles` | {'int': 5646} |
| `chromeRendererMaxPssKb` | {'int': 5646} |
| `chromeRendererPssKb` | {'int': 5646} |
| `chromeRenderers` | {'int': 5646} |
| `chromeTabs` | {'int': 5646} |
| `chromeTabsProbedProfiles` | {'int': 5646} |
| `chromeUtilityPssKb` | {'int': 5646} |
| `desktopPssKb` | {'int': 5646} |
| `hostPssKb` | {'int': 5646} |
| `kind` | {'str': 5646} |
| `memAvailableKb` | {'int': 5646} |
| `memTotalKb` | {'int': 5646} |
| `otherPssKb` | {'int': 5646} |
| `processes` | {'int': 5646} |
| `pssFallbackProcesses` | {'int': 5646} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5646} |
| `boundedLogPssKb` | {'int': 5646} |
| `boxNodeOtherPssKb` | {'int': 5646} |
| `cookiePersistPssKb` | {'int': 5646} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5646} |
| `execDaemonWindowProcesses` | {'int': 5646} |
| `execDaemonWindowPssKb` | {'int': 5646} |
| `kind` | {'str': 5646} |
| `playwrightServerPssKb` | {'int': 5646} |
| `playwrightWorkerPssKb` | {'int': 5646} |
| `sandHostPssKb` | {'int': 5646} |
| `sessionSyncPssKb` | {'int': 5646} |
| `supervisorPssKb` | {'int': 5646} |
| `uaGovernorPssKb` | {'int': 5646} |
| `unrecognizedNodeProcesses` | {'int': 5646} |
| `unrecognizedNodePssKb` | {'int': 5646} |
| `webBotAuthPssKb` | {'int': 5646} |
| `windowRouterPssKb` | {'int': 5646} |
| `xfcePanelPssKb` | {'int': 5646} |
| `xvfbPssKb` | {'int': 5646} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1252} |
| `kind` | {'str': 1252} |
| `source` | {'str': 1252} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5646 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
