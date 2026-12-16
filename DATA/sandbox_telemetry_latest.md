# sandbox_telemetry_parse — 2026-12-16 19:30:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3949575 lines=8605
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3851 |
| `process_role_sample` | 3851 |
| `store_fuse_start` | 893 |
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
| `chromeBrowserPssKb` | {'int': 3851} |
| `chromeGpuPssKb` | {'int': 3851} |
| `chromeOtherPssKb` | {'int': 3851} |
| `chromeProcesses` | {'int': 3851} |
| `chromeProfiles` | {'int': 3851} |
| `chromeRendererMaxPssKb` | {'int': 3851} |
| `chromeRendererPssKb` | {'int': 3851} |
| `chromeRenderers` | {'int': 3851} |
| `chromeTabs` | {'int': 3851} |
| `chromeTabsProbedProfiles` | {'int': 3851} |
| `chromeUtilityPssKb` | {'int': 3851} |
| `desktopPssKb` | {'int': 3851} |
| `hostPssKb` | {'int': 3851} |
| `kind` | {'str': 3851} |
| `memAvailableKb` | {'int': 3851} |
| `memTotalKb` | {'int': 3851} |
| `otherPssKb` | {'int': 3851} |
| `processes` | {'int': 3851} |
| `pssFallbackProcesses` | {'int': 3851} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3851} |
| `boundedLogPssKb` | {'int': 3851} |
| `boxNodeOtherPssKb` | {'int': 3851} |
| `cookiePersistPssKb` | {'int': 3851} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3851} |
| `execDaemonWindowProcesses` | {'int': 3851} |
| `execDaemonWindowPssKb` | {'int': 3851} |
| `kind` | {'str': 3851} |
| `playwrightServerPssKb` | {'int': 3851} |
| `playwrightWorkerPssKb` | {'int': 3851} |
| `sandHostPssKb` | {'int': 3851} |
| `sessionSyncPssKb` | {'int': 3851} |
| `supervisorPssKb` | {'int': 3851} |
| `uaGovernorPssKb` | {'int': 3851} |
| `unrecognizedNodeProcesses` | {'int': 3851} |
| `unrecognizedNodePssKb` | {'int': 3851} |
| `webBotAuthPssKb` | {'int': 3851} |
| `windowRouterPssKb` | {'int': 3851} |
| `xfcePanelPssKb` | {'int': 3851} |
| `xvfbPssKb` | {'int': 3851} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 893} |
| `kind` | {'str': 893} |
| `source` | {'str': 893} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3851 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
