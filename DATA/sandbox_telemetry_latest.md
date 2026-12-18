# sandbox_telemetry_parse — 2026-12-18 11:36:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5767369 lines=12505
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5625 |
| `process_role_sample` | 5625 |
| `store_fuse_start` | 1245 |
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
| `chromeBrowserPssKb` | {'int': 5625} |
| `chromeGpuPssKb` | {'int': 5625} |
| `chromeOtherPssKb` | {'int': 5625} |
| `chromeProcesses` | {'int': 5625} |
| `chromeProfiles` | {'int': 5625} |
| `chromeRendererMaxPssKb` | {'int': 5625} |
| `chromeRendererPssKb` | {'int': 5625} |
| `chromeRenderers` | {'int': 5625} |
| `chromeTabs` | {'int': 5625} |
| `chromeTabsProbedProfiles` | {'int': 5625} |
| `chromeUtilityPssKb` | {'int': 5625} |
| `desktopPssKb` | {'int': 5625} |
| `hostPssKb` | {'int': 5625} |
| `kind` | {'str': 5625} |
| `memAvailableKb` | {'int': 5625} |
| `memTotalKb` | {'int': 5625} |
| `otherPssKb` | {'int': 5625} |
| `processes` | {'int': 5625} |
| `pssFallbackProcesses` | {'int': 5625} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5625} |
| `boundedLogPssKb` | {'int': 5625} |
| `boxNodeOtherPssKb` | {'int': 5625} |
| `cookiePersistPssKb` | {'int': 5625} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5625} |
| `execDaemonWindowProcesses` | {'int': 5625} |
| `execDaemonWindowPssKb` | {'int': 5625} |
| `kind` | {'str': 5625} |
| `playwrightServerPssKb` | {'int': 5625} |
| `playwrightWorkerPssKb` | {'int': 5625} |
| `sandHostPssKb` | {'int': 5625} |
| `sessionSyncPssKb` | {'int': 5625} |
| `supervisorPssKb` | {'int': 5625} |
| `uaGovernorPssKb` | {'int': 5625} |
| `unrecognizedNodeProcesses` | {'int': 5625} |
| `unrecognizedNodePssKb` | {'int': 5625} |
| `webBotAuthPssKb` | {'int': 5625} |
| `windowRouterPssKb` | {'int': 5625} |
| `xfcePanelPssKb` | {'int': 5625} |
| `xvfbPssKb` | {'int': 5625} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1245} |
| `kind` | {'str': 1245} |
| `source` | {'str': 1245} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5625 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
