# sandbox_telemetry_parse — 2026-12-18 13:49:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5851635 lines=12693
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5707 |
| `process_role_sample` | 5707 |
| `store_fuse_start` | 1269 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5707} |
| `chromeGpuPssKb` | {'int': 5707} |
| `chromeOtherPssKb` | {'int': 5707} |
| `chromeProcesses` | {'int': 5707} |
| `chromeProfiles` | {'int': 5707} |
| `chromeRendererMaxPssKb` | {'int': 5707} |
| `chromeRendererPssKb` | {'int': 5707} |
| `chromeRenderers` | {'int': 5707} |
| `chromeTabs` | {'int': 5707} |
| `chromeTabsProbedProfiles` | {'int': 5707} |
| `chromeUtilityPssKb` | {'int': 5707} |
| `desktopPssKb` | {'int': 5707} |
| `hostPssKb` | {'int': 5707} |
| `kind` | {'str': 5707} |
| `memAvailableKb` | {'int': 5707} |
| `memTotalKb` | {'int': 5707} |
| `otherPssKb` | {'int': 5707} |
| `processes` | {'int': 5707} |
| `pssFallbackProcesses` | {'int': 5707} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5707} |
| `boundedLogPssKb` | {'int': 5707} |
| `boxNodeOtherPssKb` | {'int': 5707} |
| `cookiePersistPssKb` | {'int': 5707} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5707} |
| `execDaemonWindowProcesses` | {'int': 5707} |
| `execDaemonWindowPssKb` | {'int': 5707} |
| `kind` | {'str': 5707} |
| `playwrightServerPssKb` | {'int': 5707} |
| `playwrightWorkerPssKb` | {'int': 5707} |
| `sandHostPssKb` | {'int': 5707} |
| `sessionSyncPssKb` | {'int': 5707} |
| `supervisorPssKb` | {'int': 5707} |
| `uaGovernorPssKb` | {'int': 5707} |
| `unrecognizedNodeProcesses` | {'int': 5707} |
| `unrecognizedNodePssKb` | {'int': 5707} |
| `webBotAuthPssKb` | {'int': 5707} |
| `windowRouterPssKb` | {'int': 5707} |
| `xfcePanelPssKb` | {'int': 5707} |
| `xvfbPssKb` | {'int': 5707} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1269} |
| `kind` | {'str': 1269} |
| `source` | {'str': 1269} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5707 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
