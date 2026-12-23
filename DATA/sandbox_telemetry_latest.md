# sandbox_telemetry_parse — 2026-12-23 05:37:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8253868 lines=17904
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8051 |
| `process_role_sample` | 8051 |
| `store_fuse_start` | 1790 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 8051} |
| `chromeGpuPssKb` | {'int': 8051} |
| `chromeOtherPssKb` | {'int': 8051} |
| `chromeProcesses` | {'int': 8051} |
| `chromeProfiles` | {'int': 8051} |
| `chromeRendererMaxPssKb` | {'int': 8051} |
| `chromeRendererPssKb` | {'int': 8051} |
| `chromeRenderers` | {'int': 8051} |
| `chromeTabs` | {'int': 8051} |
| `chromeTabsProbedProfiles` | {'int': 8051} |
| `chromeUtilityPssKb` | {'int': 8051} |
| `desktopPssKb` | {'int': 8051} |
| `hostPssKb` | {'int': 8051} |
| `kind` | {'str': 8051} |
| `memAvailableKb` | {'int': 8051} |
| `memTotalKb` | {'int': 8051} |
| `otherPssKb` | {'int': 8051} |
| `processes` | {'int': 8051} |
| `pssFallbackProcesses` | {'int': 8051} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8051} |
| `boundedLogPssKb` | {'int': 8051} |
| `boxNodeOtherPssKb` | {'int': 8051} |
| `cookiePersistPssKb` | {'int': 8051} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8051} |
| `execDaemonWindowProcesses` | {'int': 8051} |
| `execDaemonWindowPssKb` | {'int': 8051} |
| `kind` | {'str': 8051} |
| `playwrightServerPssKb` | {'int': 8051} |
| `playwrightWorkerPssKb` | {'int': 8051} |
| `sandHostPssKb` | {'int': 8051} |
| `sessionSyncPssKb` | {'int': 8051} |
| `supervisorPssKb` | {'int': 8051} |
| `uaGovernorPssKb` | {'int': 8051} |
| `unrecognizedNodeProcesses` | {'int': 8051} |
| `unrecognizedNodePssKb` | {'int': 8051} |
| `webBotAuthPssKb` | {'int': 8051} |
| `windowRouterPssKb` | {'int': 8051} |
| `xfcePanelPssKb` | {'int': 8051} |
| `xvfbPssKb` | {'int': 8051} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1790} |
| `kind` | {'str': 1790} |
| `source` | {'str': 1790} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8051 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
