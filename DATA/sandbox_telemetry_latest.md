# sandbox_telemetry_parse — 2026-12-18 00:39:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5282610 lines=11465
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5150 |
| `process_role_sample` | 5150 |
| `store_fuse_start` | 1155 |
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
| `chromeBrowserPssKb` | {'int': 5150} |
| `chromeGpuPssKb` | {'int': 5150} |
| `chromeOtherPssKb` | {'int': 5150} |
| `chromeProcesses` | {'int': 5150} |
| `chromeProfiles` | {'int': 5150} |
| `chromeRendererMaxPssKb` | {'int': 5150} |
| `chromeRendererPssKb` | {'int': 5150} |
| `chromeRenderers` | {'int': 5150} |
| `chromeTabs` | {'int': 5150} |
| `chromeTabsProbedProfiles` | {'int': 5150} |
| `chromeUtilityPssKb` | {'int': 5150} |
| `desktopPssKb` | {'int': 5150} |
| `hostPssKb` | {'int': 5150} |
| `kind` | {'str': 5150} |
| `memAvailableKb` | {'int': 5150} |
| `memTotalKb` | {'int': 5150} |
| `otherPssKb` | {'int': 5150} |
| `processes` | {'int': 5150} |
| `pssFallbackProcesses` | {'int': 5150} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5150} |
| `boundedLogPssKb` | {'int': 5150} |
| `boxNodeOtherPssKb` | {'int': 5150} |
| `cookiePersistPssKb` | {'int': 5150} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5150} |
| `execDaemonWindowProcesses` | {'int': 5150} |
| `execDaemonWindowPssKb` | {'int': 5150} |
| `kind` | {'str': 5150} |
| `playwrightServerPssKb` | {'int': 5150} |
| `playwrightWorkerPssKb` | {'int': 5150} |
| `sandHostPssKb` | {'int': 5150} |
| `sessionSyncPssKb` | {'int': 5150} |
| `supervisorPssKb` | {'int': 5150} |
| `uaGovernorPssKb` | {'int': 5150} |
| `unrecognizedNodeProcesses` | {'int': 5150} |
| `unrecognizedNodePssKb` | {'int': 5150} |
| `webBotAuthPssKb` | {'int': 5150} |
| `windowRouterPssKb` | {'int': 5150} |
| `xfcePanelPssKb` | {'int': 5150} |
| `xvfbPssKb` | {'int': 5150} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1155} |
| `kind` | {'str': 1155} |
| `source` | {'str': 1155} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5150 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
