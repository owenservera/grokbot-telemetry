# sandbox_telemetry_parse — 2026-12-22 00:04:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7048638 lines=15283
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6878 |
| `process_role_sample` | 6878 |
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
| `chromeBrowserPssKb` | {'int': 6878} |
| `chromeGpuPssKb` | {'int': 6878} |
| `chromeOtherPssKb` | {'int': 6878} |
| `chromeProcesses` | {'int': 6878} |
| `chromeProfiles` | {'int': 6878} |
| `chromeRendererMaxPssKb` | {'int': 6878} |
| `chromeRendererPssKb` | {'int': 6878} |
| `chromeRenderers` | {'int': 6878} |
| `chromeTabs` | {'int': 6878} |
| `chromeTabsProbedProfiles` | {'int': 6878} |
| `chromeUtilityPssKb` | {'int': 6878} |
| `desktopPssKb` | {'int': 6878} |
| `hostPssKb` | {'int': 6878} |
| `kind` | {'str': 6878} |
| `memAvailableKb` | {'int': 6878} |
| `memTotalKb` | {'int': 6878} |
| `otherPssKb` | {'int': 6878} |
| `processes` | {'int': 6878} |
| `pssFallbackProcesses` | {'int': 6878} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6878} |
| `boundedLogPssKb` | {'int': 6878} |
| `boxNodeOtherPssKb` | {'int': 6878} |
| `cookiePersistPssKb` | {'int': 6878} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6878} |
| `execDaemonWindowProcesses` | {'int': 6878} |
| `execDaemonWindowPssKb` | {'int': 6878} |
| `kind` | {'str': 6878} |
| `playwrightServerPssKb` | {'int': 6878} |
| `playwrightWorkerPssKb` | {'int': 6878} |
| `sandHostPssKb` | {'int': 6878} |
| `sessionSyncPssKb` | {'int': 6878} |
| `supervisorPssKb` | {'int': 6878} |
| `uaGovernorPssKb` | {'int': 6878} |
| `unrecognizedNodeProcesses` | {'int': 6878} |
| `unrecognizedNodePssKb` | {'int': 6878} |
| `webBotAuthPssKb` | {'int': 6878} |
| `windowRouterPssKb` | {'int': 6878} |
| `xfcePanelPssKb` | {'int': 6878} |
| `xvfbPssKb` | {'int': 6878} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1515} |
| `kind` | {'str': 1515} |
| `source` | {'str': 1515} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6878 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
