# sandbox_telemetry_parse — 2026-12-23 01:25:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8076516 lines=17526
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7878 |
| `process_role_sample` | 7878 |
| `store_fuse_start` | 1758 |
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
| `chromeBrowserPssKb` | {'int': 7878} |
| `chromeGpuPssKb` | {'int': 7878} |
| `chromeOtherPssKb` | {'int': 7878} |
| `chromeProcesses` | {'int': 7878} |
| `chromeProfiles` | {'int': 7878} |
| `chromeRendererMaxPssKb` | {'int': 7878} |
| `chromeRendererPssKb` | {'int': 7878} |
| `chromeRenderers` | {'int': 7878} |
| `chromeTabs` | {'int': 7878} |
| `chromeTabsProbedProfiles` | {'int': 7878} |
| `chromeUtilityPssKb` | {'int': 7878} |
| `desktopPssKb` | {'int': 7878} |
| `hostPssKb` | {'int': 7878} |
| `kind` | {'str': 7878} |
| `memAvailableKb` | {'int': 7878} |
| `memTotalKb` | {'int': 7878} |
| `otherPssKb` | {'int': 7878} |
| `processes` | {'int': 7878} |
| `pssFallbackProcesses` | {'int': 7878} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7878} |
| `boundedLogPssKb` | {'int': 7878} |
| `boxNodeOtherPssKb` | {'int': 7878} |
| `cookiePersistPssKb` | {'int': 7878} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7878} |
| `execDaemonWindowProcesses` | {'int': 7878} |
| `execDaemonWindowPssKb` | {'int': 7878} |
| `kind` | {'str': 7878} |
| `playwrightServerPssKb` | {'int': 7878} |
| `playwrightWorkerPssKb` | {'int': 7878} |
| `sandHostPssKb` | {'int': 7878} |
| `sessionSyncPssKb` | {'int': 7878} |
| `supervisorPssKb` | {'int': 7878} |
| `uaGovernorPssKb` | {'int': 7878} |
| `unrecognizedNodeProcesses` | {'int': 7878} |
| `unrecognizedNodePssKb` | {'int': 7878} |
| `webBotAuthPssKb` | {'int': 7878} |
| `windowRouterPssKb` | {'int': 7878} |
| `xfcePanelPssKb` | {'int': 7878} |
| `xvfbPssKb` | {'int': 7878} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1758} |
| `kind` | {'str': 1758} |
| `source` | {'str': 1758} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7878 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
