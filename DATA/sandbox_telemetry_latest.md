# sandbox_telemetry_parse — 2026-12-31 17:21:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4965540 lines=7074
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3204 |
| `process_role_sample` | 3204 |
| `store_fuse_start` | 654 |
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
| `chromeBrowserPssKb` | {'int': 3204} |
| `chromeGpuPssKb` | {'int': 3204} |
| `chromeOtherPssKb` | {'int': 3204} |
| `chromeProcesses` | {'int': 3204} |
| `chromeProfiles` | {'int': 3204} |
| `chromeRendererMaxPssKb` | {'int': 3204} |
| `chromeRendererPssKb` | {'int': 3204} |
| `chromeRenderers` | {'int': 3204} |
| `chromeTabs` | {'int': 3204} |
| `chromeTabsProbedProfiles` | {'int': 3204} |
| `chromeUtilityPssKb` | {'int': 3204} |
| `desktopPssKb` | {'int': 3204} |
| `hostPssKb` | {'int': 3204} |
| `initMode` | {'str': 3204} |
| `kind` | {'str': 3204} |
| `memAvailableKb` | {'int': 3204} |
| `memTotalKb` | {'int': 3204} |
| `memoryTuning` | {'bool': 3204} |
| `otherPssKb` | {'int': 3204} |
| `processes` | {'int': 3204} |
| `pssFallbackProcesses` | {'int': 3204} |
| `pssShmemKb` | {'int': 3204} |
| `shmemKb` | {'int': 3204} |
| `systemdProcesses` | {'int': 3204} |
| `systemdPssKb` | {'int': 3204} |
| `tmpfsDevShmKb` | {'int': 3204} |
| `tmpfsOtherKb` | {'int': 3204} |
| `tmpfsRunKb` | {'int': 3204} |
| `tmpfsRunUserKb` | {'int': 3204} |
| `tmpfsTailnetKb` | {'int': 3204} |
| `tmpfsTotalUsedKb` | {'int': 3204} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3204} |
| `boundedLogPssKb` | {'int': 3204} |
| `boxNodeOtherPssKb` | {'int': 3204} |
| `boxSystemPssKb` | {'int': 3204} |
| `cookiePersistPssKb` | {'int': 3204} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3204} |
| `desktopOtherPssKb` | {'int': 3204} |
| `egressTunnelPssKb` | {'int': 3204} |
| `execDaemonPrimaryPssKb` | {'int': 3204} |
| `execDaemonWindowProcesses` | {'int': 3204} |
| `execDaemonWindowPssKb` | {'int': 3204} |
| `exitWatchPssKb` | {'int': 3204} |
| `kind` | {'str': 3204} |
| `memoryTuning` | {'bool': 3204} |
| `memoryWatchPssKb` | {'int': 3204} |
| `picomPssKb` | {'int': 3204} |
| `playwrightServerPssKb` | {'int': 3204} |
| `playwrightWorkerPssKb` | {'int': 3204} |
| `sandHostPssKb` | {'int': 3204} |
| `sessionSyncPssKb` | {'int': 3204} |
| `storeFusePssKb` | {'int': 3204} |
| `supervisorPssKb` | {'int': 3204} |
| `systemdJournaldPssKb` | {'int': 3204} |
| `systemdOtherPssKb` | {'int': 3204} |
| `trustAnchorsPssKb` | {'int': 3204} |
| `uaGovernorPssKb` | {'int': 3204} |
| `unrecognizedNodeProcesses` | {'int': 3204} |
| `unrecognizedNodePssKb` | {'int': 3204} |
| `unrecognizedOtherPssKb` | {'int': 3204} |
| `webBotAuthPssKb` | {'int': 3204} |
| `websockifyPssKb` | {'int': 3204} |
| `windowRouterPssKb` | {'int': 3204} |
| `x11vncPssKb` | {'int': 3204} |
| `xfcePanelPssKb` | {'int': 3204} |
| `xfwm4PssKb` | {'int': 3204} |
| `xvfbPssKb` | {'int': 3204} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 654} |
| `kind` | {'str': 654} |
| `source` | {'str': 654} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3204 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
