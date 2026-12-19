# sandbox_telemetry_parse — 2026-12-19 06:07:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6535817 lines=14181
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6376 |
| `process_role_sample` | 6376 |
| `store_fuse_start` | 1419 |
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
| `chromeBrowserPssKb` | {'int': 6376} |
| `chromeGpuPssKb` | {'int': 6376} |
| `chromeOtherPssKb` | {'int': 6376} |
| `chromeProcesses` | {'int': 6376} |
| `chromeProfiles` | {'int': 6376} |
| `chromeRendererMaxPssKb` | {'int': 6376} |
| `chromeRendererPssKb` | {'int': 6376} |
| `chromeRenderers` | {'int': 6376} |
| `chromeTabs` | {'int': 6376} |
| `chromeTabsProbedProfiles` | {'int': 6376} |
| `chromeUtilityPssKb` | {'int': 6376} |
| `desktopPssKb` | {'int': 6376} |
| `hostPssKb` | {'int': 6376} |
| `kind` | {'str': 6376} |
| `memAvailableKb` | {'int': 6376} |
| `memTotalKb` | {'int': 6376} |
| `otherPssKb` | {'int': 6376} |
| `processes` | {'int': 6376} |
| `pssFallbackProcesses` | {'int': 6376} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6376} |
| `boundedLogPssKb` | {'int': 6376} |
| `boxNodeOtherPssKb` | {'int': 6376} |
| `cookiePersistPssKb` | {'int': 6376} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6376} |
| `execDaemonWindowProcesses` | {'int': 6376} |
| `execDaemonWindowPssKb` | {'int': 6376} |
| `kind` | {'str': 6376} |
| `playwrightServerPssKb` | {'int': 6376} |
| `playwrightWorkerPssKb` | {'int': 6376} |
| `sandHostPssKb` | {'int': 6376} |
| `sessionSyncPssKb` | {'int': 6376} |
| `supervisorPssKb` | {'int': 6376} |
| `uaGovernorPssKb` | {'int': 6376} |
| `unrecognizedNodeProcesses` | {'int': 6376} |
| `unrecognizedNodePssKb` | {'int': 6376} |
| `webBotAuthPssKb` | {'int': 6376} |
| `windowRouterPssKb` | {'int': 6376} |
| `xfcePanelPssKb` | {'int': 6376} |
| `xvfbPssKb` | {'int': 6376} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1419} |
| `kind` | {'str': 1419} |
| `source` | {'str': 1419} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6376 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
