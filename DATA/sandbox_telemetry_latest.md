# sandbox_telemetry_parse — 2027-01-01 21:17:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6748575 lines=9644
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4353 |
| `process_role_sample` | 4353 |
| `store_fuse_start` | 926 |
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
| `chromeBrowserPssKb` | {'int': 4353} |
| `chromeGpuPssKb` | {'int': 4353} |
| `chromeOtherPssKb` | {'int': 4353} |
| `chromeProcesses` | {'int': 4353} |
| `chromeProfiles` | {'int': 4353} |
| `chromeRendererMaxPssKb` | {'int': 4353} |
| `chromeRendererPssKb` | {'int': 4353} |
| `chromeRenderers` | {'int': 4353} |
| `chromeTabs` | {'int': 4353} |
| `chromeTabsProbedProfiles` | {'int': 4353} |
| `chromeUtilityPssKb` | {'int': 4353} |
| `desktopPssKb` | {'int': 4353} |
| `hostPssKb` | {'int': 4353} |
| `initMode` | {'str': 4353} |
| `kind` | {'str': 4353} |
| `memAvailableKb` | {'int': 4353} |
| `memTotalKb` | {'int': 4353} |
| `memoryTuning` | {'bool': 4353} |
| `otherPssKb` | {'int': 4353} |
| `processes` | {'int': 4353} |
| `pssFallbackProcesses` | {'int': 4353} |
| `pssShmemKb` | {'int': 4353} |
| `shmemKb` | {'int': 4353} |
| `systemdProcesses` | {'int': 4353} |
| `systemdPssKb` | {'int': 4353} |
| `tmpfsDevShmKb` | {'int': 4353} |
| `tmpfsOtherKb` | {'int': 4353} |
| `tmpfsRunKb` | {'int': 4353} |
| `tmpfsRunUserKb` | {'int': 4353} |
| `tmpfsTailnetKb` | {'int': 4353} |
| `tmpfsTotalUsedKb` | {'int': 4353} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4353} |
| `boundedLogPssKb` | {'int': 4353} |
| `boxNodeOtherPssKb` | {'int': 4353} |
| `boxSystemPssKb` | {'int': 4353} |
| `cookiePersistPssKb` | {'int': 4353} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4353} |
| `desktopOtherPssKb` | {'int': 4353} |
| `egressTunnelPssKb` | {'int': 4353} |
| `execDaemonPrimaryPssKb` | {'int': 4353} |
| `execDaemonWindowProcesses` | {'int': 4353} |
| `execDaemonWindowPssKb` | {'int': 4353} |
| `exitWatchPssKb` | {'int': 4353} |
| `kind` | {'str': 4353} |
| `memoryTuning` | {'bool': 4353} |
| `memoryWatchPssKb` | {'int': 4353} |
| `picomPssKb` | {'int': 4353} |
| `playwrightServerPssKb` | {'int': 4353} |
| `playwrightWorkerPssKb` | {'int': 4353} |
| `sandHostPssKb` | {'int': 4353} |
| `sessionSyncPssKb` | {'int': 4353} |
| `storeFusePssKb` | {'int': 4353} |
| `supervisorPssKb` | {'int': 4353} |
| `systemdJournaldPssKb` | {'int': 4353} |
| `systemdOtherPssKb` | {'int': 4353} |
| `trustAnchorsPssKb` | {'int': 4353} |
| `uaGovernorPssKb` | {'int': 4353} |
| `unrecognizedNodeProcesses` | {'int': 4353} |
| `unrecognizedNodePssKb` | {'int': 4353} |
| `unrecognizedOtherPssKb` | {'int': 4353} |
| `webBotAuthPssKb` | {'int': 4353} |
| `websockifyPssKb` | {'int': 4353} |
| `windowRouterPssKb` | {'int': 4353} |
| `x11vncPssKb` | {'int': 4353} |
| `xfcePanelPssKb` | {'int': 4353} |
| `xfwm4PssKb` | {'int': 4353} |
| `xvfbPssKb` | {'int': 4353} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 926} |
| `kind` | {'str': 926} |
| `source` | {'str': 926} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4353 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
