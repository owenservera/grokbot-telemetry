# sandbox_telemetry_parse — 2026-12-22 00:08:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7052662 lines=15291
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6882 |
| `process_role_sample` | 6882 |
| `store_fuse_start` | 1515 |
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
| `chromeBrowserPssKb` | {'int': 6882} |
| `chromeGpuPssKb` | {'int': 6882} |
| `chromeOtherPssKb` | {'int': 6882} |
| `chromeProcesses` | {'int': 6882} |
| `chromeProfiles` | {'int': 6882} |
| `chromeRendererMaxPssKb` | {'int': 6882} |
| `chromeRendererPssKb` | {'int': 6882} |
| `chromeRenderers` | {'int': 6882} |
| `chromeTabs` | {'int': 6882} |
| `chromeTabsProbedProfiles` | {'int': 6882} |
| `chromeUtilityPssKb` | {'int': 6882} |
| `desktopPssKb` | {'int': 6882} |
| `hostPssKb` | {'int': 6882} |
| `kind` | {'str': 6882} |
| `memAvailableKb` | {'int': 6882} |
| `memTotalKb` | {'int': 6882} |
| `otherPssKb` | {'int': 6882} |
| `processes` | {'int': 6882} |
| `pssFallbackProcesses` | {'int': 6882} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6882} |
| `boundedLogPssKb` | {'int': 6882} |
| `boxNodeOtherPssKb` | {'int': 6882} |
| `cookiePersistPssKb` | {'int': 6882} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6882} |
| `execDaemonWindowProcesses` | {'int': 6882} |
| `execDaemonWindowPssKb` | {'int': 6882} |
| `kind` | {'str': 6882} |
| `playwrightServerPssKb` | {'int': 6882} |
| `playwrightWorkerPssKb` | {'int': 6882} |
| `sandHostPssKb` | {'int': 6882} |
| `sessionSyncPssKb` | {'int': 6882} |
| `supervisorPssKb` | {'int': 6882} |
| `uaGovernorPssKb` | {'int': 6882} |
| `unrecognizedNodeProcesses` | {'int': 6882} |
| `unrecognizedNodePssKb` | {'int': 6882} |
| `webBotAuthPssKb` | {'int': 6882} |
| `windowRouterPssKb` | {'int': 6882} |
| `xfcePanelPssKb` | {'int': 6882} |
| `xvfbPssKb` | {'int': 6882} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1515} |
| `kind` | {'str': 1515} |
| `source` | {'str': 1515} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6882 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
