# sandbox_telemetry_parse — 2026-12-22 11:56:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7529904 lines=16335
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7347 |
| `process_role_sample` | 7347 |
| `store_fuse_start` | 1629 |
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
| `chromeBrowserPssKb` | {'int': 7347} |
| `chromeGpuPssKb` | {'int': 7347} |
| `chromeOtherPssKb` | {'int': 7347} |
| `chromeProcesses` | {'int': 7347} |
| `chromeProfiles` | {'int': 7347} |
| `chromeRendererMaxPssKb` | {'int': 7347} |
| `chromeRendererPssKb` | {'int': 7347} |
| `chromeRenderers` | {'int': 7347} |
| `chromeTabs` | {'int': 7347} |
| `chromeTabsProbedProfiles` | {'int': 7347} |
| `chromeUtilityPssKb` | {'int': 7347} |
| `desktopPssKb` | {'int': 7347} |
| `hostPssKb` | {'int': 7347} |
| `kind` | {'str': 7347} |
| `memAvailableKb` | {'int': 7347} |
| `memTotalKb` | {'int': 7347} |
| `otherPssKb` | {'int': 7347} |
| `processes` | {'int': 7347} |
| `pssFallbackProcesses` | {'int': 7347} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7347} |
| `boundedLogPssKb` | {'int': 7347} |
| `boxNodeOtherPssKb` | {'int': 7347} |
| `cookiePersistPssKb` | {'int': 7347} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7347} |
| `execDaemonWindowProcesses` | {'int': 7347} |
| `execDaemonWindowPssKb` | {'int': 7347} |
| `kind` | {'str': 7347} |
| `playwrightServerPssKb` | {'int': 7347} |
| `playwrightWorkerPssKb` | {'int': 7347} |
| `sandHostPssKb` | {'int': 7347} |
| `sessionSyncPssKb` | {'int': 7347} |
| `supervisorPssKb` | {'int': 7347} |
| `uaGovernorPssKb` | {'int': 7347} |
| `unrecognizedNodeProcesses` | {'int': 7347} |
| `unrecognizedNodePssKb` | {'int': 7347} |
| `webBotAuthPssKb` | {'int': 7347} |
| `windowRouterPssKb` | {'int': 7347} |
| `xfcePanelPssKb` | {'int': 7347} |
| `xvfbPssKb` | {'int': 7347} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1629} |
| `kind` | {'str': 1629} |
| `source` | {'str': 1629} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7347 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
