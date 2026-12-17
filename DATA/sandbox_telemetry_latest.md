# sandbox_telemetry_parse — 2026-12-17 21:47:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5156424 lines=11195
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5027 |
| `process_role_sample` | 5027 |
| `store_fuse_start` | 1131 |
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
| `chromeBrowserPssKb` | {'int': 5027} |
| `chromeGpuPssKb` | {'int': 5027} |
| `chromeOtherPssKb` | {'int': 5027} |
| `chromeProcesses` | {'int': 5027} |
| `chromeProfiles` | {'int': 5027} |
| `chromeRendererMaxPssKb` | {'int': 5027} |
| `chromeRendererPssKb` | {'int': 5027} |
| `chromeRenderers` | {'int': 5027} |
| `chromeTabs` | {'int': 5027} |
| `chromeTabsProbedProfiles` | {'int': 5027} |
| `chromeUtilityPssKb` | {'int': 5027} |
| `desktopPssKb` | {'int': 5027} |
| `hostPssKb` | {'int': 5027} |
| `kind` | {'str': 5027} |
| `memAvailableKb` | {'int': 5027} |
| `memTotalKb` | {'int': 5027} |
| `otherPssKb` | {'int': 5027} |
| `processes` | {'int': 5027} |
| `pssFallbackProcesses` | {'int': 5027} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5027} |
| `boundedLogPssKb` | {'int': 5027} |
| `boxNodeOtherPssKb` | {'int': 5027} |
| `cookiePersistPssKb` | {'int': 5027} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5027} |
| `execDaemonWindowProcesses` | {'int': 5027} |
| `execDaemonWindowPssKb` | {'int': 5027} |
| `kind` | {'str': 5027} |
| `playwrightServerPssKb` | {'int': 5027} |
| `playwrightWorkerPssKb` | {'int': 5027} |
| `sandHostPssKb` | {'int': 5027} |
| `sessionSyncPssKb` | {'int': 5027} |
| `supervisorPssKb` | {'int': 5027} |
| `uaGovernorPssKb` | {'int': 5027} |
| `unrecognizedNodeProcesses` | {'int': 5027} |
| `unrecognizedNodePssKb` | {'int': 5027} |
| `webBotAuthPssKb` | {'int': 5027} |
| `windowRouterPssKb` | {'int': 5027} |
| `xfcePanelPssKb` | {'int': 5027} |
| `xvfbPssKb` | {'int': 5027} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1131} |
| `kind` | {'str': 1131} |
| `source` | {'str': 1131} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5027 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
