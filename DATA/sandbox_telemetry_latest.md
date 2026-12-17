# sandbox_telemetry_parse — 2026-12-17 22:36:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5189397 lines=11267
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5059 |
| `process_role_sample` | 5059 |
| `store_fuse_start` | 1139 |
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
| `chromeBrowserPssKb` | {'int': 5059} |
| `chromeGpuPssKb` | {'int': 5059} |
| `chromeOtherPssKb` | {'int': 5059} |
| `chromeProcesses` | {'int': 5059} |
| `chromeProfiles` | {'int': 5059} |
| `chromeRendererMaxPssKb` | {'int': 5059} |
| `chromeRendererPssKb` | {'int': 5059} |
| `chromeRenderers` | {'int': 5059} |
| `chromeTabs` | {'int': 5059} |
| `chromeTabsProbedProfiles` | {'int': 5059} |
| `chromeUtilityPssKb` | {'int': 5059} |
| `desktopPssKb` | {'int': 5059} |
| `hostPssKb` | {'int': 5059} |
| `kind` | {'str': 5059} |
| `memAvailableKb` | {'int': 5059} |
| `memTotalKb` | {'int': 5059} |
| `otherPssKb` | {'int': 5059} |
| `processes` | {'int': 5059} |
| `pssFallbackProcesses` | {'int': 5059} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5059} |
| `boundedLogPssKb` | {'int': 5059} |
| `boxNodeOtherPssKb` | {'int': 5059} |
| `cookiePersistPssKb` | {'int': 5059} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5059} |
| `execDaemonWindowProcesses` | {'int': 5059} |
| `execDaemonWindowPssKb` | {'int': 5059} |
| `kind` | {'str': 5059} |
| `playwrightServerPssKb` | {'int': 5059} |
| `playwrightWorkerPssKb` | {'int': 5059} |
| `sandHostPssKb` | {'int': 5059} |
| `sessionSyncPssKb` | {'int': 5059} |
| `supervisorPssKb` | {'int': 5059} |
| `uaGovernorPssKb` | {'int': 5059} |
| `unrecognizedNodeProcesses` | {'int': 5059} |
| `unrecognizedNodePssKb` | {'int': 5059} |
| `webBotAuthPssKb` | {'int': 5059} |
| `windowRouterPssKb` | {'int': 5059} |
| `xfcePanelPssKb` | {'int': 5059} |
| `xvfbPssKb` | {'int': 5059} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1139} |
| `kind` | {'str': 1139} |
| `source` | {'str': 1139} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5059 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
