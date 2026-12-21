# sandbox_telemetry_parse — 2026-12-21 22:24:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6974957 lines=15122
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6806 |
| `process_role_sample` | 6806 |
| `store_fuse_start` | 1498 |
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
| `chromeBrowserPssKb` | {'int': 6806} |
| `chromeGpuPssKb` | {'int': 6806} |
| `chromeOtherPssKb` | {'int': 6806} |
| `chromeProcesses` | {'int': 6806} |
| `chromeProfiles` | {'int': 6806} |
| `chromeRendererMaxPssKb` | {'int': 6806} |
| `chromeRendererPssKb` | {'int': 6806} |
| `chromeRenderers` | {'int': 6806} |
| `chromeTabs` | {'int': 6806} |
| `chromeTabsProbedProfiles` | {'int': 6806} |
| `chromeUtilityPssKb` | {'int': 6806} |
| `desktopPssKb` | {'int': 6806} |
| `hostPssKb` | {'int': 6806} |
| `kind` | {'str': 6806} |
| `memAvailableKb` | {'int': 6806} |
| `memTotalKb` | {'int': 6806} |
| `otherPssKb` | {'int': 6806} |
| `processes` | {'int': 6806} |
| `pssFallbackProcesses` | {'int': 6806} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6806} |
| `boundedLogPssKb` | {'int': 6806} |
| `boxNodeOtherPssKb` | {'int': 6806} |
| `cookiePersistPssKb` | {'int': 6806} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6806} |
| `execDaemonWindowProcesses` | {'int': 6806} |
| `execDaemonWindowPssKb` | {'int': 6806} |
| `kind` | {'str': 6806} |
| `playwrightServerPssKb` | {'int': 6806} |
| `playwrightWorkerPssKb` | {'int': 6806} |
| `sandHostPssKb` | {'int': 6806} |
| `sessionSyncPssKb` | {'int': 6806} |
| `supervisorPssKb` | {'int': 6806} |
| `uaGovernorPssKb` | {'int': 6806} |
| `unrecognizedNodeProcesses` | {'int': 6806} |
| `unrecognizedNodePssKb` | {'int': 6806} |
| `webBotAuthPssKb` | {'int': 6806} |
| `windowRouterPssKb` | {'int': 6806} |
| `xfcePanelPssKb` | {'int': 6806} |
| `xvfbPssKb` | {'int': 6806} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1498} |
| `kind` | {'str': 1498} |
| `source` | {'str': 1498} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6806 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
