# sandbox_telemetry_parse — 2027-01-01 10:57:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6090778 lines=8698
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3929 |
| `process_role_sample` | 3929 |
| `store_fuse_start` | 828 |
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
| `chromeBrowserPssKb` | {'int': 3929} |
| `chromeGpuPssKb` | {'int': 3929} |
| `chromeOtherPssKb` | {'int': 3929} |
| `chromeProcesses` | {'int': 3929} |
| `chromeProfiles` | {'int': 3929} |
| `chromeRendererMaxPssKb` | {'int': 3929} |
| `chromeRendererPssKb` | {'int': 3929} |
| `chromeRenderers` | {'int': 3929} |
| `chromeTabs` | {'int': 3929} |
| `chromeTabsProbedProfiles` | {'int': 3929} |
| `chromeUtilityPssKb` | {'int': 3929} |
| `desktopPssKb` | {'int': 3929} |
| `hostPssKb` | {'int': 3929} |
| `initMode` | {'str': 3929} |
| `kind` | {'str': 3929} |
| `memAvailableKb` | {'int': 3929} |
| `memTotalKb` | {'int': 3929} |
| `memoryTuning` | {'bool': 3929} |
| `otherPssKb` | {'int': 3929} |
| `processes` | {'int': 3929} |
| `pssFallbackProcesses` | {'int': 3929} |
| `pssShmemKb` | {'int': 3929} |
| `shmemKb` | {'int': 3929} |
| `systemdProcesses` | {'int': 3929} |
| `systemdPssKb` | {'int': 3929} |
| `tmpfsDevShmKb` | {'int': 3929} |
| `tmpfsOtherKb` | {'int': 3929} |
| `tmpfsRunKb` | {'int': 3929} |
| `tmpfsRunUserKb` | {'int': 3929} |
| `tmpfsTailnetKb` | {'int': 3929} |
| `tmpfsTotalUsedKb` | {'int': 3929} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3929} |
| `boundedLogPssKb` | {'int': 3929} |
| `boxNodeOtherPssKb` | {'int': 3929} |
| `boxSystemPssKb` | {'int': 3929} |
| `cookiePersistPssKb` | {'int': 3929} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3929} |
| `desktopOtherPssKb` | {'int': 3929} |
| `egressTunnelPssKb` | {'int': 3929} |
| `execDaemonPrimaryPssKb` | {'int': 3929} |
| `execDaemonWindowProcesses` | {'int': 3929} |
| `execDaemonWindowPssKb` | {'int': 3929} |
| `exitWatchPssKb` | {'int': 3929} |
| `kind` | {'str': 3929} |
| `memoryTuning` | {'bool': 3929} |
| `memoryWatchPssKb` | {'int': 3929} |
| `picomPssKb` | {'int': 3929} |
| `playwrightServerPssKb` | {'int': 3929} |
| `playwrightWorkerPssKb` | {'int': 3929} |
| `sandHostPssKb` | {'int': 3929} |
| `sessionSyncPssKb` | {'int': 3929} |
| `storeFusePssKb` | {'int': 3929} |
| `supervisorPssKb` | {'int': 3929} |
| `systemdJournaldPssKb` | {'int': 3929} |
| `systemdOtherPssKb` | {'int': 3929} |
| `trustAnchorsPssKb` | {'int': 3929} |
| `uaGovernorPssKb` | {'int': 3929} |
| `unrecognizedNodeProcesses` | {'int': 3929} |
| `unrecognizedNodePssKb` | {'int': 3929} |
| `unrecognizedOtherPssKb` | {'int': 3929} |
| `webBotAuthPssKb` | {'int': 3929} |
| `websockifyPssKb` | {'int': 3929} |
| `windowRouterPssKb` | {'int': 3929} |
| `x11vncPssKb` | {'int': 3929} |
| `xfcePanelPssKb` | {'int': 3929} |
| `xfwm4PssKb` | {'int': 3929} |
| `xvfbPssKb` | {'int': 3929} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 828} |
| `kind` | {'str': 828} |
| `source` | {'str': 828} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3929 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
