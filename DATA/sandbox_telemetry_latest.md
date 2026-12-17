# sandbox_telemetry_parse — 2026-12-17 04:47:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4374519 lines=9517
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4265 |
| `process_role_sample` | 4265 |
| `store_fuse_start` | 977 |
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
| `chromeBrowserPssKb` | {'int': 4265} |
| `chromeGpuPssKb` | {'int': 4265} |
| `chromeOtherPssKb` | {'int': 4265} |
| `chromeProcesses` | {'int': 4265} |
| `chromeProfiles` | {'int': 4265} |
| `chromeRendererMaxPssKb` | {'int': 4265} |
| `chromeRendererPssKb` | {'int': 4265} |
| `chromeRenderers` | {'int': 4265} |
| `chromeTabs` | {'int': 4265} |
| `chromeTabsProbedProfiles` | {'int': 4265} |
| `chromeUtilityPssKb` | {'int': 4265} |
| `desktopPssKb` | {'int': 4265} |
| `hostPssKb` | {'int': 4265} |
| `kind` | {'str': 4265} |
| `memAvailableKb` | {'int': 4265} |
| `memTotalKb` | {'int': 4265} |
| `otherPssKb` | {'int': 4265} |
| `processes` | {'int': 4265} |
| `pssFallbackProcesses` | {'int': 4265} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4265} |
| `boundedLogPssKb` | {'int': 4265} |
| `boxNodeOtherPssKb` | {'int': 4265} |
| `cookiePersistPssKb` | {'int': 4265} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4265} |
| `execDaemonWindowProcesses` | {'int': 4265} |
| `execDaemonWindowPssKb` | {'int': 4265} |
| `kind` | {'str': 4265} |
| `playwrightServerPssKb` | {'int': 4265} |
| `playwrightWorkerPssKb` | {'int': 4265} |
| `sandHostPssKb` | {'int': 4265} |
| `sessionSyncPssKb` | {'int': 4265} |
| `supervisorPssKb` | {'int': 4265} |
| `uaGovernorPssKb` | {'int': 4265} |
| `unrecognizedNodeProcesses` | {'int': 4265} |
| `unrecognizedNodePssKb` | {'int': 4265} |
| `webBotAuthPssKb` | {'int': 4265} |
| `windowRouterPssKb` | {'int': 4265} |
| `xfcePanelPssKb` | {'int': 4265} |
| `xvfbPssKb` | {'int': 4265} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 977} |
| `kind` | {'str': 977} |
| `source` | {'str': 977} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4265 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
