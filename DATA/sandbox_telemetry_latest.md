# sandbox_telemetry_parse — 2026-12-22 01:14:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7094642 lines=15383
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6923 |
| `process_role_sample` | 6923 |
| `store_fuse_start` | 1525 |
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
| `chromeBrowserPssKb` | {'int': 6923} |
| `chromeGpuPssKb` | {'int': 6923} |
| `chromeOtherPssKb` | {'int': 6923} |
| `chromeProcesses` | {'int': 6923} |
| `chromeProfiles` | {'int': 6923} |
| `chromeRendererMaxPssKb` | {'int': 6923} |
| `chromeRendererPssKb` | {'int': 6923} |
| `chromeRenderers` | {'int': 6923} |
| `chromeTabs` | {'int': 6923} |
| `chromeTabsProbedProfiles` | {'int': 6923} |
| `chromeUtilityPssKb` | {'int': 6923} |
| `desktopPssKb` | {'int': 6923} |
| `hostPssKb` | {'int': 6923} |
| `kind` | {'str': 6923} |
| `memAvailableKb` | {'int': 6923} |
| `memTotalKb` | {'int': 6923} |
| `otherPssKb` | {'int': 6923} |
| `processes` | {'int': 6923} |
| `pssFallbackProcesses` | {'int': 6923} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6923} |
| `boundedLogPssKb` | {'int': 6923} |
| `boxNodeOtherPssKb` | {'int': 6923} |
| `cookiePersistPssKb` | {'int': 6923} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6923} |
| `execDaemonWindowProcesses` | {'int': 6923} |
| `execDaemonWindowPssKb` | {'int': 6923} |
| `kind` | {'str': 6923} |
| `playwrightServerPssKb` | {'int': 6923} |
| `playwrightWorkerPssKb` | {'int': 6923} |
| `sandHostPssKb` | {'int': 6923} |
| `sessionSyncPssKb` | {'int': 6923} |
| `supervisorPssKb` | {'int': 6923} |
| `uaGovernorPssKb` | {'int': 6923} |
| `unrecognizedNodeProcesses` | {'int': 6923} |
| `unrecognizedNodePssKb` | {'int': 6923} |
| `webBotAuthPssKb` | {'int': 6923} |
| `windowRouterPssKb` | {'int': 6923} |
| `xfcePanelPssKb` | {'int': 6923} |
| `xvfbPssKb` | {'int': 6923} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1525} |
| `kind` | {'str': 1525} |
| `source` | {'str': 1525} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6923 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
