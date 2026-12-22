# sandbox_telemetry_parse — 2026-12-22 12:45:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7565892 lines=16413
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7382 |
| `process_role_sample` | 7382 |
| `store_fuse_start` | 1637 |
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
| `chromeBrowserPssKb` | {'int': 7382} |
| `chromeGpuPssKb` | {'int': 7382} |
| `chromeOtherPssKb` | {'int': 7382} |
| `chromeProcesses` | {'int': 7382} |
| `chromeProfiles` | {'int': 7382} |
| `chromeRendererMaxPssKb` | {'int': 7382} |
| `chromeRendererPssKb` | {'int': 7382} |
| `chromeRenderers` | {'int': 7382} |
| `chromeTabs` | {'int': 7382} |
| `chromeTabsProbedProfiles` | {'int': 7382} |
| `chromeUtilityPssKb` | {'int': 7382} |
| `desktopPssKb` | {'int': 7382} |
| `hostPssKb` | {'int': 7382} |
| `kind` | {'str': 7382} |
| `memAvailableKb` | {'int': 7382} |
| `memTotalKb` | {'int': 7382} |
| `otherPssKb` | {'int': 7382} |
| `processes` | {'int': 7382} |
| `pssFallbackProcesses` | {'int': 7382} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7382} |
| `boundedLogPssKb` | {'int': 7382} |
| `boxNodeOtherPssKb` | {'int': 7382} |
| `cookiePersistPssKb` | {'int': 7382} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7382} |
| `execDaemonWindowProcesses` | {'int': 7382} |
| `execDaemonWindowPssKb` | {'int': 7382} |
| `kind` | {'str': 7382} |
| `playwrightServerPssKb` | {'int': 7382} |
| `playwrightWorkerPssKb` | {'int': 7382} |
| `sandHostPssKb` | {'int': 7382} |
| `sessionSyncPssKb` | {'int': 7382} |
| `supervisorPssKb` | {'int': 7382} |
| `uaGovernorPssKb` | {'int': 7382} |
| `unrecognizedNodeProcesses` | {'int': 7382} |
| `unrecognizedNodePssKb` | {'int': 7382} |
| `webBotAuthPssKb` | {'int': 7382} |
| `windowRouterPssKb` | {'int': 7382} |
| `xfcePanelPssKb` | {'int': 7382} |
| `xvfbPssKb` | {'int': 7382} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1637} |
| `kind` | {'str': 1637} |
| `source` | {'str': 1637} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7382 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
