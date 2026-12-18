# sandbox_telemetry_parse — 2026-12-18 01:40:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5324525 lines=11554
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5191 |
| `process_role_sample` | 5191 |
| `store_fuse_start` | 1162 |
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
| `chromeBrowserPssKb` | {'int': 5191} |
| `chromeGpuPssKb` | {'int': 5191} |
| `chromeOtherPssKb` | {'int': 5191} |
| `chromeProcesses` | {'int': 5191} |
| `chromeProfiles` | {'int': 5191} |
| `chromeRendererMaxPssKb` | {'int': 5191} |
| `chromeRendererPssKb` | {'int': 5191} |
| `chromeRenderers` | {'int': 5191} |
| `chromeTabs` | {'int': 5191} |
| `chromeTabsProbedProfiles` | {'int': 5191} |
| `chromeUtilityPssKb` | {'int': 5191} |
| `desktopPssKb` | {'int': 5191} |
| `hostPssKb` | {'int': 5191} |
| `kind` | {'str': 5191} |
| `memAvailableKb` | {'int': 5191} |
| `memTotalKb` | {'int': 5191} |
| `otherPssKb` | {'int': 5191} |
| `processes` | {'int': 5191} |
| `pssFallbackProcesses` | {'int': 5191} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5191} |
| `boundedLogPssKb` | {'int': 5191} |
| `boxNodeOtherPssKb` | {'int': 5191} |
| `cookiePersistPssKb` | {'int': 5191} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5191} |
| `execDaemonWindowProcesses` | {'int': 5191} |
| `execDaemonWindowPssKb` | {'int': 5191} |
| `kind` | {'str': 5191} |
| `playwrightServerPssKb` | {'int': 5191} |
| `playwrightWorkerPssKb` | {'int': 5191} |
| `sandHostPssKb` | {'int': 5191} |
| `sessionSyncPssKb` | {'int': 5191} |
| `supervisorPssKb` | {'int': 5191} |
| `uaGovernorPssKb` | {'int': 5191} |
| `unrecognizedNodeProcesses` | {'int': 5191} |
| `unrecognizedNodePssKb` | {'int': 5191} |
| `webBotAuthPssKb` | {'int': 5191} |
| `windowRouterPssKb` | {'int': 5191} |
| `xfcePanelPssKb` | {'int': 5191} |
| `xvfbPssKb` | {'int': 5191} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1162} |
| `kind` | {'str': 1162} |
| `source` | {'str': 1162} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5191 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
