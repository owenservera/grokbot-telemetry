# sandbox_telemetry_parse — 2026-12-17 21:51:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5159536 lines=11202
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5030 |
| `process_role_sample` | 5030 |
| `store_fuse_start` | 1132 |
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
| `chromeBrowserPssKb` | {'int': 5030} |
| `chromeGpuPssKb` | {'int': 5030} |
| `chromeOtherPssKb` | {'int': 5030} |
| `chromeProcesses` | {'int': 5030} |
| `chromeProfiles` | {'int': 5030} |
| `chromeRendererMaxPssKb` | {'int': 5030} |
| `chromeRendererPssKb` | {'int': 5030} |
| `chromeRenderers` | {'int': 5030} |
| `chromeTabs` | {'int': 5030} |
| `chromeTabsProbedProfiles` | {'int': 5030} |
| `chromeUtilityPssKb` | {'int': 5030} |
| `desktopPssKb` | {'int': 5030} |
| `hostPssKb` | {'int': 5030} |
| `kind` | {'str': 5030} |
| `memAvailableKb` | {'int': 5030} |
| `memTotalKb` | {'int': 5030} |
| `otherPssKb` | {'int': 5030} |
| `processes` | {'int': 5030} |
| `pssFallbackProcesses` | {'int': 5030} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5030} |
| `boundedLogPssKb` | {'int': 5030} |
| `boxNodeOtherPssKb` | {'int': 5030} |
| `cookiePersistPssKb` | {'int': 5030} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5030} |
| `execDaemonWindowProcesses` | {'int': 5030} |
| `execDaemonWindowPssKb` | {'int': 5030} |
| `kind` | {'str': 5030} |
| `playwrightServerPssKb` | {'int': 5030} |
| `playwrightWorkerPssKb` | {'int': 5030} |
| `sandHostPssKb` | {'int': 5030} |
| `sessionSyncPssKb` | {'int': 5030} |
| `supervisorPssKb` | {'int': 5030} |
| `uaGovernorPssKb` | {'int': 5030} |
| `unrecognizedNodeProcesses` | {'int': 5030} |
| `unrecognizedNodePssKb` | {'int': 5030} |
| `webBotAuthPssKb` | {'int': 5030} |
| `windowRouterPssKb` | {'int': 5030} |
| `xfcePanelPssKb` | {'int': 5030} |
| `xvfbPssKb` | {'int': 5030} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1132} |
| `kind` | {'str': 1132} |
| `source` | {'str': 1132} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5030 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
