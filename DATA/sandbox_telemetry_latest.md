# sandbox_telemetry_parse — 2026-12-23 01:18:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8069362 lines=17511
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7871 |
| `process_role_sample` | 7871 |
| `store_fuse_start` | 1757 |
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
| `chromeBrowserPssKb` | {'int': 7871} |
| `chromeGpuPssKb` | {'int': 7871} |
| `chromeOtherPssKb` | {'int': 7871} |
| `chromeProcesses` | {'int': 7871} |
| `chromeProfiles` | {'int': 7871} |
| `chromeRendererMaxPssKb` | {'int': 7871} |
| `chromeRendererPssKb` | {'int': 7871} |
| `chromeRenderers` | {'int': 7871} |
| `chromeTabs` | {'int': 7871} |
| `chromeTabsProbedProfiles` | {'int': 7871} |
| `chromeUtilityPssKb` | {'int': 7871} |
| `desktopPssKb` | {'int': 7871} |
| `hostPssKb` | {'int': 7871} |
| `kind` | {'str': 7871} |
| `memAvailableKb` | {'int': 7871} |
| `memTotalKb` | {'int': 7871} |
| `otherPssKb` | {'int': 7871} |
| `processes` | {'int': 7871} |
| `pssFallbackProcesses` | {'int': 7871} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7871} |
| `boundedLogPssKb` | {'int': 7871} |
| `boxNodeOtherPssKb` | {'int': 7871} |
| `cookiePersistPssKb` | {'int': 7871} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7871} |
| `execDaemonWindowProcesses` | {'int': 7871} |
| `execDaemonWindowPssKb` | {'int': 7871} |
| `kind` | {'str': 7871} |
| `playwrightServerPssKb` | {'int': 7871} |
| `playwrightWorkerPssKb` | {'int': 7871} |
| `sandHostPssKb` | {'int': 7871} |
| `sessionSyncPssKb` | {'int': 7871} |
| `supervisorPssKb` | {'int': 7871} |
| `uaGovernorPssKb` | {'int': 7871} |
| `unrecognizedNodeProcesses` | {'int': 7871} |
| `unrecognizedNodePssKb` | {'int': 7871} |
| `webBotAuthPssKb` | {'int': 7871} |
| `windowRouterPssKb` | {'int': 7871} |
| `xfcePanelPssKb` | {'int': 7871} |
| `xvfbPssKb` | {'int': 7871} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1757} |
| `kind` | {'str': 1757} |
| `source` | {'str': 1757} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7871 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
