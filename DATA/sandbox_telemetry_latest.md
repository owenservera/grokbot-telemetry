# sandbox_telemetry_parse — 2026-12-23 06:04:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8279231 lines=17955
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8076 |
| `process_role_sample` | 8076 |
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
| `chromeBrowserPssKb` | {'int': 8076} |
| `chromeGpuPssKb` | {'int': 8076} |
| `chromeOtherPssKb` | {'int': 8076} |
| `chromeProcesses` | {'int': 8076} |
| `chromeProfiles` | {'int': 8076} |
| `chromeRendererMaxPssKb` | {'int': 8076} |
| `chromeRendererPssKb` | {'int': 8076} |
| `chromeRenderers` | {'int': 8076} |
| `chromeTabs` | {'int': 8076} |
| `chromeTabsProbedProfiles` | {'int': 8076} |
| `chromeUtilityPssKb` | {'int': 8076} |
| `desktopPssKb` | {'int': 8076} |
| `hostPssKb` | {'int': 8076} |
| `kind` | {'str': 8076} |
| `memAvailableKb` | {'int': 8076} |
| `memTotalKb` | {'int': 8076} |
| `otherPssKb` | {'int': 8076} |
| `processes` | {'int': 8076} |
| `pssFallbackProcesses` | {'int': 8076} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8076} |
| `boundedLogPssKb` | {'int': 8076} |
| `boxNodeOtherPssKb` | {'int': 8076} |
| `cookiePersistPssKb` | {'int': 8076} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8076} |
| `execDaemonWindowProcesses` | {'int': 8076} |
| `execDaemonWindowPssKb` | {'int': 8076} |
| `kind` | {'str': 8076} |
| `playwrightServerPssKb` | {'int': 8076} |
| `playwrightWorkerPssKb` | {'int': 8076} |
| `sandHostPssKb` | {'int': 8076} |
| `sessionSyncPssKb` | {'int': 8076} |
| `supervisorPssKb` | {'int': 8076} |
| `uaGovernorPssKb` | {'int': 8076} |
| `unrecognizedNodeProcesses` | {'int': 8076} |
| `unrecognizedNodePssKb` | {'int': 8076} |
| `webBotAuthPssKb` | {'int': 8076} |
| `windowRouterPssKb` | {'int': 8076} |
| `xfcePanelPssKb` | {'int': 8076} |
| `xvfbPssKb` | {'int': 8076} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1791} |
| `kind` | {'str': 1791} |
| `source` | {'str': 1791} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8076 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
