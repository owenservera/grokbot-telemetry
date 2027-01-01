# sandbox_telemetry_parse — 2027-01-01 09:28:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5991786 lines=8559
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3865 |
| `process_role_sample` | 3865 |
| `store_fuse_start` | 817 |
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
| `chromeBrowserPssKb` | {'int': 3865} |
| `chromeGpuPssKb` | {'int': 3865} |
| `chromeOtherPssKb` | {'int': 3865} |
| `chromeProcesses` | {'int': 3865} |
| `chromeProfiles` | {'int': 3865} |
| `chromeRendererMaxPssKb` | {'int': 3865} |
| `chromeRendererPssKb` | {'int': 3865} |
| `chromeRenderers` | {'int': 3865} |
| `chromeTabs` | {'int': 3865} |
| `chromeTabsProbedProfiles` | {'int': 3865} |
| `chromeUtilityPssKb` | {'int': 3865} |
| `desktopPssKb` | {'int': 3865} |
| `hostPssKb` | {'int': 3865} |
| `initMode` | {'str': 3865} |
| `kind` | {'str': 3865} |
| `memAvailableKb` | {'int': 3865} |
| `memTotalKb` | {'int': 3865} |
| `memoryTuning` | {'bool': 3865} |
| `otherPssKb` | {'int': 3865} |
| `processes` | {'int': 3865} |
| `pssFallbackProcesses` | {'int': 3865} |
| `pssShmemKb` | {'int': 3865} |
| `shmemKb` | {'int': 3865} |
| `systemdProcesses` | {'int': 3865} |
| `systemdPssKb` | {'int': 3865} |
| `tmpfsDevShmKb` | {'int': 3865} |
| `tmpfsOtherKb` | {'int': 3865} |
| `tmpfsRunKb` | {'int': 3865} |
| `tmpfsRunUserKb` | {'int': 3865} |
| `tmpfsTailnetKb` | {'int': 3865} |
| `tmpfsTotalUsedKb` | {'int': 3865} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3865} |
| `boundedLogPssKb` | {'int': 3865} |
| `boxNodeOtherPssKb` | {'int': 3865} |
| `boxSystemPssKb` | {'int': 3865} |
| `cookiePersistPssKb` | {'int': 3865} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3865} |
| `desktopOtherPssKb` | {'int': 3865} |
| `egressTunnelPssKb` | {'int': 3865} |
| `execDaemonPrimaryPssKb` | {'int': 3865} |
| `execDaemonWindowProcesses` | {'int': 3865} |
| `execDaemonWindowPssKb` | {'int': 3865} |
| `exitWatchPssKb` | {'int': 3865} |
| `kind` | {'str': 3865} |
| `memoryTuning` | {'bool': 3865} |
| `memoryWatchPssKb` | {'int': 3865} |
| `picomPssKb` | {'int': 3865} |
| `playwrightServerPssKb` | {'int': 3865} |
| `playwrightWorkerPssKb` | {'int': 3865} |
| `sandHostPssKb` | {'int': 3865} |
| `sessionSyncPssKb` | {'int': 3865} |
| `storeFusePssKb` | {'int': 3865} |
| `supervisorPssKb` | {'int': 3865} |
| `systemdJournaldPssKb` | {'int': 3865} |
| `systemdOtherPssKb` | {'int': 3865} |
| `trustAnchorsPssKb` | {'int': 3865} |
| `uaGovernorPssKb` | {'int': 3865} |
| `unrecognizedNodeProcesses` | {'int': 3865} |
| `unrecognizedNodePssKb` | {'int': 3865} |
| `unrecognizedOtherPssKb` | {'int': 3865} |
| `webBotAuthPssKb` | {'int': 3865} |
| `websockifyPssKb` | {'int': 3865} |
| `windowRouterPssKb` | {'int': 3865} |
| `x11vncPssKb` | {'int': 3865} |
| `xfcePanelPssKb` | {'int': 3865} |
| `xfwm4PssKb` | {'int': 3865} |
| `xvfbPssKb` | {'int': 3865} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 817} |
| `kind` | {'str': 817} |
| `source` | {'str': 817} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3865 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
