# sandbox_telemetry_parse — 2026-12-22 00:43:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7073150 lines=15336
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6902 |
| `process_role_sample` | 6902 |
| `store_fuse_start` | 1520 |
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
| `chromeBrowserPssKb` | {'int': 6902} |
| `chromeGpuPssKb` | {'int': 6902} |
| `chromeOtherPssKb` | {'int': 6902} |
| `chromeProcesses` | {'int': 6902} |
| `chromeProfiles` | {'int': 6902} |
| `chromeRendererMaxPssKb` | {'int': 6902} |
| `chromeRendererPssKb` | {'int': 6902} |
| `chromeRenderers` | {'int': 6902} |
| `chromeTabs` | {'int': 6902} |
| `chromeTabsProbedProfiles` | {'int': 6902} |
| `chromeUtilityPssKb` | {'int': 6902} |
| `desktopPssKb` | {'int': 6902} |
| `hostPssKb` | {'int': 6902} |
| `kind` | {'str': 6902} |
| `memAvailableKb` | {'int': 6902} |
| `memTotalKb` | {'int': 6902} |
| `otherPssKb` | {'int': 6902} |
| `processes` | {'int': 6902} |
| `pssFallbackProcesses` | {'int': 6902} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6902} |
| `boundedLogPssKb` | {'int': 6902} |
| `boxNodeOtherPssKb` | {'int': 6902} |
| `cookiePersistPssKb` | {'int': 6902} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6902} |
| `execDaemonWindowProcesses` | {'int': 6902} |
| `execDaemonWindowPssKb` | {'int': 6902} |
| `kind` | {'str': 6902} |
| `playwrightServerPssKb` | {'int': 6902} |
| `playwrightWorkerPssKb` | {'int': 6902} |
| `sandHostPssKb` | {'int': 6902} |
| `sessionSyncPssKb` | {'int': 6902} |
| `supervisorPssKb` | {'int': 6902} |
| `uaGovernorPssKb` | {'int': 6902} |
| `unrecognizedNodeProcesses` | {'int': 6902} |
| `unrecognizedNodePssKb` | {'int': 6902} |
| `webBotAuthPssKb` | {'int': 6902} |
| `windowRouterPssKb` | {'int': 6902} |
| `xfcePanelPssKb` | {'int': 6902} |
| `xvfbPssKb` | {'int': 6902} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1520} |
| `kind` | {'str': 1520} |
| `source` | {'str': 1520} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6902 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
