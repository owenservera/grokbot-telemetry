# sandbox_telemetry_parse — 2026-12-22 12:16:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7545215 lines=16367
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7362 |
| `process_role_sample` | 7362 |
| `store_fuse_start` | 1631 |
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
| `chromeBrowserPssKb` | {'int': 7362} |
| `chromeGpuPssKb` | {'int': 7362} |
| `chromeOtherPssKb` | {'int': 7362} |
| `chromeProcesses` | {'int': 7362} |
| `chromeProfiles` | {'int': 7362} |
| `chromeRendererMaxPssKb` | {'int': 7362} |
| `chromeRendererPssKb` | {'int': 7362} |
| `chromeRenderers` | {'int': 7362} |
| `chromeTabs` | {'int': 7362} |
| `chromeTabsProbedProfiles` | {'int': 7362} |
| `chromeUtilityPssKb` | {'int': 7362} |
| `desktopPssKb` | {'int': 7362} |
| `hostPssKb` | {'int': 7362} |
| `kind` | {'str': 7362} |
| `memAvailableKb` | {'int': 7362} |
| `memTotalKb` | {'int': 7362} |
| `otherPssKb` | {'int': 7362} |
| `processes` | {'int': 7362} |
| `pssFallbackProcesses` | {'int': 7362} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7362} |
| `boundedLogPssKb` | {'int': 7362} |
| `boxNodeOtherPssKb` | {'int': 7362} |
| `cookiePersistPssKb` | {'int': 7362} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7362} |
| `execDaemonWindowProcesses` | {'int': 7362} |
| `execDaemonWindowPssKb` | {'int': 7362} |
| `kind` | {'str': 7362} |
| `playwrightServerPssKb` | {'int': 7362} |
| `playwrightWorkerPssKb` | {'int': 7362} |
| `sandHostPssKb` | {'int': 7362} |
| `sessionSyncPssKb` | {'int': 7362} |
| `supervisorPssKb` | {'int': 7362} |
| `uaGovernorPssKb` | {'int': 7362} |
| `unrecognizedNodeProcesses` | {'int': 7362} |
| `unrecognizedNodePssKb` | {'int': 7362} |
| `webBotAuthPssKb` | {'int': 7362} |
| `windowRouterPssKb` | {'int': 7362} |
| `xfcePanelPssKb` | {'int': 7362} |
| `xvfbPssKb` | {'int': 7362} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1631} |
| `kind` | {'str': 1631} |
| `source` | {'str': 1631} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7362 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
