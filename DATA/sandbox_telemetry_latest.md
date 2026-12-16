# sandbox_telemetry_parse — 2026-12-16 04:18:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3273007 lines=7164
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3191 |
| `process_role_sample` | 3191 |
| `store_fuse_start` | 772 |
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
| `chromeBrowserPssKb` | {'int': 3191} |
| `chromeGpuPssKb` | {'int': 3191} |
| `chromeOtherPssKb` | {'int': 3191} |
| `chromeProcesses` | {'int': 3191} |
| `chromeProfiles` | {'int': 3191} |
| `chromeRendererMaxPssKb` | {'int': 3191} |
| `chromeRendererPssKb` | {'int': 3191} |
| `chromeRenderers` | {'int': 3191} |
| `chromeTabs` | {'int': 3191} |
| `chromeTabsProbedProfiles` | {'int': 3191} |
| `chromeUtilityPssKb` | {'int': 3191} |
| `desktopPssKb` | {'int': 3191} |
| `hostPssKb` | {'int': 3191} |
| `kind` | {'str': 3191} |
| `memAvailableKb` | {'int': 3191} |
| `memTotalKb` | {'int': 3191} |
| `otherPssKb` | {'int': 3191} |
| `processes` | {'int': 3191} |
| `pssFallbackProcesses` | {'int': 3191} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3191} |
| `boundedLogPssKb` | {'int': 3191} |
| `boxNodeOtherPssKb` | {'int': 3191} |
| `cookiePersistPssKb` | {'int': 3191} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3191} |
| `execDaemonWindowProcesses` | {'int': 3191} |
| `execDaemonWindowPssKb` | {'int': 3191} |
| `kind` | {'str': 3191} |
| `playwrightServerPssKb` | {'int': 3191} |
| `playwrightWorkerPssKb` | {'int': 3191} |
| `sandHostPssKb` | {'int': 3191} |
| `sessionSyncPssKb` | {'int': 3191} |
| `supervisorPssKb` | {'int': 3191} |
| `uaGovernorPssKb` | {'int': 3191} |
| `unrecognizedNodeProcesses` | {'int': 3191} |
| `unrecognizedNodePssKb` | {'int': 3191} |
| `webBotAuthPssKb` | {'int': 3191} |
| `windowRouterPssKb` | {'int': 3191} |
| `xfcePanelPssKb` | {'int': 3191} |
| `xvfbPssKb` | {'int': 3191} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 772} |
| `kind` | {'str': 772} |
| `source` | {'str': 772} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3191 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
