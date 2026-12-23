# sandbox_telemetry_parse — 2026-12-23 06:43:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8308926 lines=18018
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8105 |
| `process_role_sample` | 8105 |
| `store_fuse_start` | 1796 |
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
| `chromeBrowserPssKb` | {'int': 8105} |
| `chromeGpuPssKb` | {'int': 8105} |
| `chromeOtherPssKb` | {'int': 8105} |
| `chromeProcesses` | {'int': 8105} |
| `chromeProfiles` | {'int': 8105} |
| `chromeRendererMaxPssKb` | {'int': 8105} |
| `chromeRendererPssKb` | {'int': 8105} |
| `chromeRenderers` | {'int': 8105} |
| `chromeTabs` | {'int': 8105} |
| `chromeTabsProbedProfiles` | {'int': 8105} |
| `chromeUtilityPssKb` | {'int': 8105} |
| `desktopPssKb` | {'int': 8105} |
| `hostPssKb` | {'int': 8105} |
| `kind` | {'str': 8105} |
| `memAvailableKb` | {'int': 8105} |
| `memTotalKb` | {'int': 8105} |
| `otherPssKb` | {'int': 8105} |
| `processes` | {'int': 8105} |
| `pssFallbackProcesses` | {'int': 8105} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8105} |
| `boundedLogPssKb` | {'int': 8105} |
| `boxNodeOtherPssKb` | {'int': 8105} |
| `cookiePersistPssKb` | {'int': 8105} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8105} |
| `execDaemonWindowProcesses` | {'int': 8105} |
| `execDaemonWindowPssKb` | {'int': 8105} |
| `kind` | {'str': 8105} |
| `playwrightServerPssKb` | {'int': 8105} |
| `playwrightWorkerPssKb` | {'int': 8105} |
| `sandHostPssKb` | {'int': 8105} |
| `sessionSyncPssKb` | {'int': 8105} |
| `supervisorPssKb` | {'int': 8105} |
| `uaGovernorPssKb` | {'int': 8105} |
| `unrecognizedNodeProcesses` | {'int': 8105} |
| `unrecognizedNodePssKb` | {'int': 8105} |
| `webBotAuthPssKb` | {'int': 8105} |
| `windowRouterPssKb` | {'int': 8105} |
| `xfcePanelPssKb` | {'int': 8105} |
| `xvfbPssKb` | {'int': 8105} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1796} |
| `kind` | {'str': 1796} |
| `source` | {'str': 1796} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8105 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
