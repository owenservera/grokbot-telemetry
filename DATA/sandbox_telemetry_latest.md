# sandbox_telemetry_parse — 2026-12-23 05:44:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8260952 lines=17918
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8058 |
| `process_role_sample` | 8058 |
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
| `chromeBrowserPssKb` | {'int': 8058} |
| `chromeGpuPssKb` | {'int': 8058} |
| `chromeOtherPssKb` | {'int': 8058} |
| `chromeProcesses` | {'int': 8058} |
| `chromeProfiles` | {'int': 8058} |
| `chromeRendererMaxPssKb` | {'int': 8058} |
| `chromeRendererPssKb` | {'int': 8058} |
| `chromeRenderers` | {'int': 8058} |
| `chromeTabs` | {'int': 8058} |
| `chromeTabsProbedProfiles` | {'int': 8058} |
| `chromeUtilityPssKb` | {'int': 8058} |
| `desktopPssKb` | {'int': 8058} |
| `hostPssKb` | {'int': 8058} |
| `kind` | {'str': 8058} |
| `memAvailableKb` | {'int': 8058} |
| `memTotalKb` | {'int': 8058} |
| `otherPssKb` | {'int': 8058} |
| `processes` | {'int': 8058} |
| `pssFallbackProcesses` | {'int': 8058} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8058} |
| `boundedLogPssKb` | {'int': 8058} |
| `boxNodeOtherPssKb` | {'int': 8058} |
| `cookiePersistPssKb` | {'int': 8058} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8058} |
| `execDaemonWindowProcesses` | {'int': 8058} |
| `execDaemonWindowPssKb` | {'int': 8058} |
| `kind` | {'str': 8058} |
| `playwrightServerPssKb` | {'int': 8058} |
| `playwrightWorkerPssKb` | {'int': 8058} |
| `sandHostPssKb` | {'int': 8058} |
| `sessionSyncPssKb` | {'int': 8058} |
| `supervisorPssKb` | {'int': 8058} |
| `uaGovernorPssKb` | {'int': 8058} |
| `unrecognizedNodeProcesses` | {'int': 8058} |
| `unrecognizedNodePssKb` | {'int': 8058} |
| `webBotAuthPssKb` | {'int': 8058} |
| `windowRouterPssKb` | {'int': 8058} |
| `xfcePanelPssKb` | {'int': 8058} |
| `xvfbPssKb` | {'int': 8058} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1790} |
| `kind` | {'str': 1790} |
| `source` | {'str': 1790} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8058 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
