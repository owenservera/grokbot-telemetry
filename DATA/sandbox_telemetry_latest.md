# sandbox_telemetry_parse — 2026-12-18 19:48:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6089575 lines=13217
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5939 |
| `process_role_sample` | 5939 |
| `store_fuse_start` | 1329 |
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
| `chromeBrowserPssKb` | {'int': 5939} |
| `chromeGpuPssKb` | {'int': 5939} |
| `chromeOtherPssKb` | {'int': 5939} |
| `chromeProcesses` | {'int': 5939} |
| `chromeProfiles` | {'int': 5939} |
| `chromeRendererMaxPssKb` | {'int': 5939} |
| `chromeRendererPssKb` | {'int': 5939} |
| `chromeRenderers` | {'int': 5939} |
| `chromeTabs` | {'int': 5939} |
| `chromeTabsProbedProfiles` | {'int': 5939} |
| `chromeUtilityPssKb` | {'int': 5939} |
| `desktopPssKb` | {'int': 5939} |
| `hostPssKb` | {'int': 5939} |
| `kind` | {'str': 5939} |
| `memAvailableKb` | {'int': 5939} |
| `memTotalKb` | {'int': 5939} |
| `otherPssKb` | {'int': 5939} |
| `processes` | {'int': 5939} |
| `pssFallbackProcesses` | {'int': 5939} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5939} |
| `boundedLogPssKb` | {'int': 5939} |
| `boxNodeOtherPssKb` | {'int': 5939} |
| `cookiePersistPssKb` | {'int': 5939} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5939} |
| `execDaemonWindowProcesses` | {'int': 5939} |
| `execDaemonWindowPssKb` | {'int': 5939} |
| `kind` | {'str': 5939} |
| `playwrightServerPssKb` | {'int': 5939} |
| `playwrightWorkerPssKb` | {'int': 5939} |
| `sandHostPssKb` | {'int': 5939} |
| `sessionSyncPssKb` | {'int': 5939} |
| `supervisorPssKb` | {'int': 5939} |
| `uaGovernorPssKb` | {'int': 5939} |
| `unrecognizedNodeProcesses` | {'int': 5939} |
| `unrecognizedNodePssKb` | {'int': 5939} |
| `webBotAuthPssKb` | {'int': 5939} |
| `windowRouterPssKb` | {'int': 5939} |
| `xfcePanelPssKb` | {'int': 5939} |
| `xvfbPssKb` | {'int': 5939} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1329} |
| `kind` | {'str': 1329} |
| `source` | {'str': 1329} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5939 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
