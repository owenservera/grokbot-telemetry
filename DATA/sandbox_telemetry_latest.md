# sandbox_telemetry_parse — 2026-12-23 05:54:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8269121 lines=17935
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8066 |
| `process_role_sample` | 8066 |
| `store_fuse_start` | 1791 |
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
| `chromeBrowserPssKb` | {'int': 8066} |
| `chromeGpuPssKb` | {'int': 8066} |
| `chromeOtherPssKb` | {'int': 8066} |
| `chromeProcesses` | {'int': 8066} |
| `chromeProfiles` | {'int': 8066} |
| `chromeRendererMaxPssKb` | {'int': 8066} |
| `chromeRendererPssKb` | {'int': 8066} |
| `chromeRenderers` | {'int': 8066} |
| `chromeTabs` | {'int': 8066} |
| `chromeTabsProbedProfiles` | {'int': 8066} |
| `chromeUtilityPssKb` | {'int': 8066} |
| `desktopPssKb` | {'int': 8066} |
| `hostPssKb` | {'int': 8066} |
| `kind` | {'str': 8066} |
| `memAvailableKb` | {'int': 8066} |
| `memTotalKb` | {'int': 8066} |
| `otherPssKb` | {'int': 8066} |
| `processes` | {'int': 8066} |
| `pssFallbackProcesses` | {'int': 8066} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8066} |
| `boundedLogPssKb` | {'int': 8066} |
| `boxNodeOtherPssKb` | {'int': 8066} |
| `cookiePersistPssKb` | {'int': 8066} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8066} |
| `execDaemonWindowProcesses` | {'int': 8066} |
| `execDaemonWindowPssKb` | {'int': 8066} |
| `kind` | {'str': 8066} |
| `playwrightServerPssKb` | {'int': 8066} |
| `playwrightWorkerPssKb` | {'int': 8066} |
| `sandHostPssKb` | {'int': 8066} |
| `sessionSyncPssKb` | {'int': 8066} |
| `supervisorPssKb` | {'int': 8066} |
| `uaGovernorPssKb` | {'int': 8066} |
| `unrecognizedNodeProcesses` | {'int': 8066} |
| `unrecognizedNodePssKb` | {'int': 8066} |
| `webBotAuthPssKb` | {'int': 8066} |
| `windowRouterPssKb` | {'int': 8066} |
| `xfcePanelPssKb` | {'int': 8066} |
| `xvfbPssKb` | {'int': 8066} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1791} |
| `kind` | {'str': 1791} |
| `source` | {'str': 1791} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8066 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
