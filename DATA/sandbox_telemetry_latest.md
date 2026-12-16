# sandbox_telemetry_parse — 2026-12-16 15:38:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3767532 lines=8222
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3673 |
| `process_role_sample` | 3673 |
| `store_fuse_start` | 866 |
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
| `chromeBrowserPssKb` | {'int': 3673} |
| `chromeGpuPssKb` | {'int': 3673} |
| `chromeOtherPssKb` | {'int': 3673} |
| `chromeProcesses` | {'int': 3673} |
| `chromeProfiles` | {'int': 3673} |
| `chromeRendererMaxPssKb` | {'int': 3673} |
| `chromeRendererPssKb` | {'int': 3673} |
| `chromeRenderers` | {'int': 3673} |
| `chromeTabs` | {'int': 3673} |
| `chromeTabsProbedProfiles` | {'int': 3673} |
| `chromeUtilityPssKb` | {'int': 3673} |
| `desktopPssKb` | {'int': 3673} |
| `hostPssKb` | {'int': 3673} |
| `kind` | {'str': 3673} |
| `memAvailableKb` | {'int': 3673} |
| `memTotalKb` | {'int': 3673} |
| `otherPssKb` | {'int': 3673} |
| `processes` | {'int': 3673} |
| `pssFallbackProcesses` | {'int': 3673} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3673} |
| `boundedLogPssKb` | {'int': 3673} |
| `boxNodeOtherPssKb` | {'int': 3673} |
| `cookiePersistPssKb` | {'int': 3673} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3673} |
| `execDaemonWindowProcesses` | {'int': 3673} |
| `execDaemonWindowPssKb` | {'int': 3673} |
| `kind` | {'str': 3673} |
| `playwrightServerPssKb` | {'int': 3673} |
| `playwrightWorkerPssKb` | {'int': 3673} |
| `sandHostPssKb` | {'int': 3673} |
| `sessionSyncPssKb` | {'int': 3673} |
| `supervisorPssKb` | {'int': 3673} |
| `uaGovernorPssKb` | {'int': 3673} |
| `unrecognizedNodeProcesses` | {'int': 3673} |
| `unrecognizedNodePssKb` | {'int': 3673} |
| `webBotAuthPssKb` | {'int': 3673} |
| `windowRouterPssKb` | {'int': 3673} |
| `xfcePanelPssKb` | {'int': 3673} |
| `xvfbPssKb` | {'int': 3673} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 866} |
| `kind` | {'str': 866} |
| `source` | {'str': 866} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3673 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
