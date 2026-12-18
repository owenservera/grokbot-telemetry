# sandbox_telemetry_parse — 2026-12-18 18:13:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6021888 lines=13069
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5873 |
| `process_role_sample` | 5873 |
| `store_fuse_start` | 1313 |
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
| `chromeBrowserPssKb` | {'int': 5873} |
| `chromeGpuPssKb` | {'int': 5873} |
| `chromeOtherPssKb` | {'int': 5873} |
| `chromeProcesses` | {'int': 5873} |
| `chromeProfiles` | {'int': 5873} |
| `chromeRendererMaxPssKb` | {'int': 5873} |
| `chromeRendererPssKb` | {'int': 5873} |
| `chromeRenderers` | {'int': 5873} |
| `chromeTabs` | {'int': 5873} |
| `chromeTabsProbedProfiles` | {'int': 5873} |
| `chromeUtilityPssKb` | {'int': 5873} |
| `desktopPssKb` | {'int': 5873} |
| `hostPssKb` | {'int': 5873} |
| `kind` | {'str': 5873} |
| `memAvailableKb` | {'int': 5873} |
| `memTotalKb` | {'int': 5873} |
| `otherPssKb` | {'int': 5873} |
| `processes` | {'int': 5873} |
| `pssFallbackProcesses` | {'int': 5873} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5873} |
| `boundedLogPssKb` | {'int': 5873} |
| `boxNodeOtherPssKb` | {'int': 5873} |
| `cookiePersistPssKb` | {'int': 5873} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5873} |
| `execDaemonWindowProcesses` | {'int': 5873} |
| `execDaemonWindowPssKb` | {'int': 5873} |
| `kind` | {'str': 5873} |
| `playwrightServerPssKb` | {'int': 5873} |
| `playwrightWorkerPssKb` | {'int': 5873} |
| `sandHostPssKb` | {'int': 5873} |
| `sessionSyncPssKb` | {'int': 5873} |
| `supervisorPssKb` | {'int': 5873} |
| `uaGovernorPssKb` | {'int': 5873} |
| `unrecognizedNodeProcesses` | {'int': 5873} |
| `unrecognizedNodePssKb` | {'int': 5873} |
| `webBotAuthPssKb` | {'int': 5873} |
| `windowRouterPssKb` | {'int': 5873} |
| `xfcePanelPssKb` | {'int': 5873} |
| `xvfbPssKb` | {'int': 5873} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1313} |
| `kind` | {'str': 1313} |
| `source` | {'str': 1313} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5873 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
