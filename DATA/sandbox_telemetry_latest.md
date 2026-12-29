# sandbox_telemetry_parse — 2026-12-29 01:35:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=773789 lines=1105
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 499 |
| `process_role_sample` | 499 |
| `store_fuse_start` | 99 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 499} |
| `chromeGpuPssKb` | {'int': 499} |
| `chromeOtherPssKb` | {'int': 499} |
| `chromeProcesses` | {'int': 499} |
| `chromeProfiles` | {'int': 499} |
| `chromeRendererMaxPssKb` | {'int': 499} |
| `chromeRendererPssKb` | {'int': 499} |
| `chromeRenderers` | {'int': 499} |
| `chromeTabs` | {'int': 499} |
| `chromeTabsProbedProfiles` | {'int': 499} |
| `chromeUtilityPssKb` | {'int': 499} |
| `desktopPssKb` | {'int': 499} |
| `hostPssKb` | {'int': 499} |
| `initMode` | {'str': 499} |
| `kind` | {'str': 499} |
| `memAvailableKb` | {'int': 499} |
| `memTotalKb` | {'int': 499} |
| `memoryTuning` | {'bool': 499} |
| `otherPssKb` | {'int': 499} |
| `processes` | {'int': 499} |
| `pssFallbackProcesses` | {'int': 499} |
| `pssShmemKb` | {'int': 499} |
| `shmemKb` | {'int': 499} |
| `systemdProcesses` | {'int': 499} |
| `systemdPssKb` | {'int': 499} |
| `tmpfsDevShmKb` | {'int': 499} |
| `tmpfsOtherKb` | {'int': 499} |
| `tmpfsRunKb` | {'int': 499} |
| `tmpfsRunUserKb` | {'int': 499} |
| `tmpfsTailnetKb` | {'int': 499} |
| `tmpfsTotalUsedKb` | {'int': 499} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 499} |
| `boundedLogPssKb` | {'int': 499} |
| `boxNodeOtherPssKb` | {'int': 499} |
| `boxSystemPssKb` | {'int': 499} |
| `cookiePersistPssKb` | {'int': 499} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 499} |
| `desktopOtherPssKb` | {'int': 499} |
| `egressTunnelPssKb` | {'int': 499} |
| `execDaemonPrimaryPssKb` | {'int': 499} |
| `execDaemonWindowProcesses` | {'int': 499} |
| `execDaemonWindowPssKb` | {'int': 499} |
| `exitWatchPssKb` | {'int': 499} |
| `kind` | {'str': 499} |
| `memoryTuning` | {'bool': 499} |
| `memoryWatchPssKb` | {'int': 499} |
| `picomPssKb` | {'int': 499} |
| `playwrightServerPssKb` | {'int': 499} |
| `playwrightWorkerPssKb` | {'int': 499} |
| `sandHostPssKb` | {'int': 499} |
| `sessionSyncPssKb` | {'int': 499} |
| `storeFusePssKb` | {'int': 499} |
| `supervisorPssKb` | {'int': 499} |
| `systemdJournaldPssKb` | {'int': 499} |
| `systemdOtherPssKb` | {'int': 499} |
| `trustAnchorsPssKb` | {'int': 499} |
| `uaGovernorPssKb` | {'int': 499} |
| `unrecognizedNodeProcesses` | {'int': 499} |
| `unrecognizedNodePssKb` | {'int': 499} |
| `unrecognizedOtherPssKb` | {'int': 499} |
| `webBotAuthPssKb` | {'int': 499} |
| `websockifyPssKb` | {'int': 499} |
| `windowRouterPssKb` | {'int': 499} |
| `x11vncPssKb` | {'int': 499} |
| `xfcePanelPssKb` | {'int': 499} |
| `xfwm4PssKb` | {'int': 499} |
| `xvfbPssKb` | {'int': 499} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 99} |
| `kind` | {'str': 99} |
| `source` | {'str': 99} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=499 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
