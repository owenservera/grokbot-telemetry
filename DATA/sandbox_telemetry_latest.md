# sandbox_telemetry_parse — 2026-12-22 02:34:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7150070 lines=15506
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6977 |
| `process_role_sample` | 6977 |
| `store_fuse_start` | 1540 |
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
| `chromeBrowserPssKb` | {'int': 6977} |
| `chromeGpuPssKb` | {'int': 6977} |
| `chromeOtherPssKb` | {'int': 6977} |
| `chromeProcesses` | {'int': 6977} |
| `chromeProfiles` | {'int': 6977} |
| `chromeRendererMaxPssKb` | {'int': 6977} |
| `chromeRendererPssKb` | {'int': 6977} |
| `chromeRenderers` | {'int': 6977} |
| `chromeTabs` | {'int': 6977} |
| `chromeTabsProbedProfiles` | {'int': 6977} |
| `chromeUtilityPssKb` | {'int': 6977} |
| `desktopPssKb` | {'int': 6977} |
| `hostPssKb` | {'int': 6977} |
| `kind` | {'str': 6977} |
| `memAvailableKb` | {'int': 6977} |
| `memTotalKb` | {'int': 6977} |
| `otherPssKb` | {'int': 6977} |
| `processes` | {'int': 6977} |
| `pssFallbackProcesses` | {'int': 6977} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6977} |
| `boundedLogPssKb` | {'int': 6977} |
| `boxNodeOtherPssKb` | {'int': 6977} |
| `cookiePersistPssKb` | {'int': 6977} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6977} |
| `execDaemonWindowProcesses` | {'int': 6977} |
| `execDaemonWindowPssKb` | {'int': 6977} |
| `kind` | {'str': 6977} |
| `playwrightServerPssKb` | {'int': 6977} |
| `playwrightWorkerPssKb` | {'int': 6977} |
| `sandHostPssKb` | {'int': 6977} |
| `sessionSyncPssKb` | {'int': 6977} |
| `supervisorPssKb` | {'int': 6977} |
| `uaGovernorPssKb` | {'int': 6977} |
| `unrecognizedNodeProcesses` | {'int': 6977} |
| `unrecognizedNodePssKb` | {'int': 6977} |
| `webBotAuthPssKb` | {'int': 6977} |
| `windowRouterPssKb` | {'int': 6977} |
| `xfcePanelPssKb` | {'int': 6977} |
| `xvfbPssKb` | {'int': 6977} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1540} |
| `kind` | {'str': 1540} |
| `source` | {'str': 1540} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6977 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
