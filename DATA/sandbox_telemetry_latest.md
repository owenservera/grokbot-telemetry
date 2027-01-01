# sandbox_telemetry_parse — 2027-01-01 05:12:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5712267 lines=8154
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3685 |
| `process_role_sample` | 3685 |
| `store_fuse_start` | 772 |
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
| `chromeBrowserPssKb` | {'int': 3685} |
| `chromeGpuPssKb` | {'int': 3685} |
| `chromeOtherPssKb` | {'int': 3685} |
| `chromeProcesses` | {'int': 3685} |
| `chromeProfiles` | {'int': 3685} |
| `chromeRendererMaxPssKb` | {'int': 3685} |
| `chromeRendererPssKb` | {'int': 3685} |
| `chromeRenderers` | {'int': 3685} |
| `chromeTabs` | {'int': 3685} |
| `chromeTabsProbedProfiles` | {'int': 3685} |
| `chromeUtilityPssKb` | {'int': 3685} |
| `desktopPssKb` | {'int': 3685} |
| `hostPssKb` | {'int': 3685} |
| `initMode` | {'str': 3685} |
| `kind` | {'str': 3685} |
| `memAvailableKb` | {'int': 3685} |
| `memTotalKb` | {'int': 3685} |
| `memoryTuning` | {'bool': 3685} |
| `otherPssKb` | {'int': 3685} |
| `processes` | {'int': 3685} |
| `pssFallbackProcesses` | {'int': 3685} |
| `pssShmemKb` | {'int': 3685} |
| `shmemKb` | {'int': 3685} |
| `systemdProcesses` | {'int': 3685} |
| `systemdPssKb` | {'int': 3685} |
| `tmpfsDevShmKb` | {'int': 3685} |
| `tmpfsOtherKb` | {'int': 3685} |
| `tmpfsRunKb` | {'int': 3685} |
| `tmpfsRunUserKb` | {'int': 3685} |
| `tmpfsTailnetKb` | {'int': 3685} |
| `tmpfsTotalUsedKb` | {'int': 3685} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3685} |
| `boundedLogPssKb` | {'int': 3685} |
| `boxNodeOtherPssKb` | {'int': 3685} |
| `boxSystemPssKb` | {'int': 3685} |
| `cookiePersistPssKb` | {'int': 3685} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3685} |
| `desktopOtherPssKb` | {'int': 3685} |
| `egressTunnelPssKb` | {'int': 3685} |
| `execDaemonPrimaryPssKb` | {'int': 3685} |
| `execDaemonWindowProcesses` | {'int': 3685} |
| `execDaemonWindowPssKb` | {'int': 3685} |
| `exitWatchPssKb` | {'int': 3685} |
| `kind` | {'str': 3685} |
| `memoryTuning` | {'bool': 3685} |
| `memoryWatchPssKb` | {'int': 3685} |
| `picomPssKb` | {'int': 3685} |
| `playwrightServerPssKb` | {'int': 3685} |
| `playwrightWorkerPssKb` | {'int': 3685} |
| `sandHostPssKb` | {'int': 3685} |
| `sessionSyncPssKb` | {'int': 3685} |
| `storeFusePssKb` | {'int': 3685} |
| `supervisorPssKb` | {'int': 3685} |
| `systemdJournaldPssKb` | {'int': 3685} |
| `systemdOtherPssKb` | {'int': 3685} |
| `trustAnchorsPssKb` | {'int': 3685} |
| `uaGovernorPssKb` | {'int': 3685} |
| `unrecognizedNodeProcesses` | {'int': 3685} |
| `unrecognizedNodePssKb` | {'int': 3685} |
| `unrecognizedOtherPssKb` | {'int': 3685} |
| `webBotAuthPssKb` | {'int': 3685} |
| `websockifyPssKb` | {'int': 3685} |
| `windowRouterPssKb` | {'int': 3685} |
| `x11vncPssKb` | {'int': 3685} |
| `xfcePanelPssKb` | {'int': 3685} |
| `xfwm4PssKb` | {'int': 3685} |
| `xvfbPssKb` | {'int': 3685} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 772} |
| `kind` | {'str': 772} |
| `source` | {'str': 772} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3685 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
