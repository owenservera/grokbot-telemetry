# sandbox_telemetry_parse — 2027-01-01 03:54:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5629886 lines=8034
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3632 |
| `process_role_sample` | 3632 |
| `store_fuse_start` | 758 |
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
| `chromeBrowserPssKb` | {'int': 3632} |
| `chromeGpuPssKb` | {'int': 3632} |
| `chromeOtherPssKb` | {'int': 3632} |
| `chromeProcesses` | {'int': 3632} |
| `chromeProfiles` | {'int': 3632} |
| `chromeRendererMaxPssKb` | {'int': 3632} |
| `chromeRendererPssKb` | {'int': 3632} |
| `chromeRenderers` | {'int': 3632} |
| `chromeTabs` | {'int': 3632} |
| `chromeTabsProbedProfiles` | {'int': 3632} |
| `chromeUtilityPssKb` | {'int': 3632} |
| `desktopPssKb` | {'int': 3632} |
| `hostPssKb` | {'int': 3632} |
| `initMode` | {'str': 3632} |
| `kind` | {'str': 3632} |
| `memAvailableKb` | {'int': 3632} |
| `memTotalKb` | {'int': 3632} |
| `memoryTuning` | {'bool': 3632} |
| `otherPssKb` | {'int': 3632} |
| `processes` | {'int': 3632} |
| `pssFallbackProcesses` | {'int': 3632} |
| `pssShmemKb` | {'int': 3632} |
| `shmemKb` | {'int': 3632} |
| `systemdProcesses` | {'int': 3632} |
| `systemdPssKb` | {'int': 3632} |
| `tmpfsDevShmKb` | {'int': 3632} |
| `tmpfsOtherKb` | {'int': 3632} |
| `tmpfsRunKb` | {'int': 3632} |
| `tmpfsRunUserKb` | {'int': 3632} |
| `tmpfsTailnetKb` | {'int': 3632} |
| `tmpfsTotalUsedKb` | {'int': 3632} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3632} |
| `boundedLogPssKb` | {'int': 3632} |
| `boxNodeOtherPssKb` | {'int': 3632} |
| `boxSystemPssKb` | {'int': 3632} |
| `cookiePersistPssKb` | {'int': 3632} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3632} |
| `desktopOtherPssKb` | {'int': 3632} |
| `egressTunnelPssKb` | {'int': 3632} |
| `execDaemonPrimaryPssKb` | {'int': 3632} |
| `execDaemonWindowProcesses` | {'int': 3632} |
| `execDaemonWindowPssKb` | {'int': 3632} |
| `exitWatchPssKb` | {'int': 3632} |
| `kind` | {'str': 3632} |
| `memoryTuning` | {'bool': 3632} |
| `memoryWatchPssKb` | {'int': 3632} |
| `picomPssKb` | {'int': 3632} |
| `playwrightServerPssKb` | {'int': 3632} |
| `playwrightWorkerPssKb` | {'int': 3632} |
| `sandHostPssKb` | {'int': 3632} |
| `sessionSyncPssKb` | {'int': 3632} |
| `storeFusePssKb` | {'int': 3632} |
| `supervisorPssKb` | {'int': 3632} |
| `systemdJournaldPssKb` | {'int': 3632} |
| `systemdOtherPssKb` | {'int': 3632} |
| `trustAnchorsPssKb` | {'int': 3632} |
| `uaGovernorPssKb` | {'int': 3632} |
| `unrecognizedNodeProcesses` | {'int': 3632} |
| `unrecognizedNodePssKb` | {'int': 3632} |
| `unrecognizedOtherPssKb` | {'int': 3632} |
| `webBotAuthPssKb` | {'int': 3632} |
| `websockifyPssKb` | {'int': 3632} |
| `windowRouterPssKb` | {'int': 3632} |
| `x11vncPssKb` | {'int': 3632} |
| `xfcePanelPssKb` | {'int': 3632} |
| `xfwm4PssKb` | {'int': 3632} |
| `xvfbPssKb` | {'int': 3632} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 758} |
| `kind` | {'str': 758} |
| `source` | {'str': 758} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3632 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
