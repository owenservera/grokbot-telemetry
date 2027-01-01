# sandbox_telemetry_parse — 2027-01-01 15:31:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6365727 lines=9098
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4106 |
| `process_role_sample` | 4106 |
| `store_fuse_start` | 874 |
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
| `chromeBrowserPssKb` | {'int': 4106} |
| `chromeGpuPssKb` | {'int': 4106} |
| `chromeOtherPssKb` | {'int': 4106} |
| `chromeProcesses` | {'int': 4106} |
| `chromeProfiles` | {'int': 4106} |
| `chromeRendererMaxPssKb` | {'int': 4106} |
| `chromeRendererPssKb` | {'int': 4106} |
| `chromeRenderers` | {'int': 4106} |
| `chromeTabs` | {'int': 4106} |
| `chromeTabsProbedProfiles` | {'int': 4106} |
| `chromeUtilityPssKb` | {'int': 4106} |
| `desktopPssKb` | {'int': 4106} |
| `hostPssKb` | {'int': 4106} |
| `initMode` | {'str': 4106} |
| `kind` | {'str': 4106} |
| `memAvailableKb` | {'int': 4106} |
| `memTotalKb` | {'int': 4106} |
| `memoryTuning` | {'bool': 4106} |
| `otherPssKb` | {'int': 4106} |
| `processes` | {'int': 4106} |
| `pssFallbackProcesses` | {'int': 4106} |
| `pssShmemKb` | {'int': 4106} |
| `shmemKb` | {'int': 4106} |
| `systemdProcesses` | {'int': 4106} |
| `systemdPssKb` | {'int': 4106} |
| `tmpfsDevShmKb` | {'int': 4106} |
| `tmpfsOtherKb` | {'int': 4106} |
| `tmpfsRunKb` | {'int': 4106} |
| `tmpfsRunUserKb` | {'int': 4106} |
| `tmpfsTailnetKb` | {'int': 4106} |
| `tmpfsTotalUsedKb` | {'int': 4106} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4106} |
| `boundedLogPssKb` | {'int': 4106} |
| `boxNodeOtherPssKb` | {'int': 4106} |
| `boxSystemPssKb` | {'int': 4106} |
| `cookiePersistPssKb` | {'int': 4106} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4106} |
| `desktopOtherPssKb` | {'int': 4106} |
| `egressTunnelPssKb` | {'int': 4106} |
| `execDaemonPrimaryPssKb` | {'int': 4106} |
| `execDaemonWindowProcesses` | {'int': 4106} |
| `execDaemonWindowPssKb` | {'int': 4106} |
| `exitWatchPssKb` | {'int': 4106} |
| `kind` | {'str': 4106} |
| `memoryTuning` | {'bool': 4106} |
| `memoryWatchPssKb` | {'int': 4106} |
| `picomPssKb` | {'int': 4106} |
| `playwrightServerPssKb` | {'int': 4106} |
| `playwrightWorkerPssKb` | {'int': 4106} |
| `sandHostPssKb` | {'int': 4106} |
| `sessionSyncPssKb` | {'int': 4106} |
| `storeFusePssKb` | {'int': 4106} |
| `supervisorPssKb` | {'int': 4106} |
| `systemdJournaldPssKb` | {'int': 4106} |
| `systemdOtherPssKb` | {'int': 4106} |
| `trustAnchorsPssKb` | {'int': 4106} |
| `uaGovernorPssKb` | {'int': 4106} |
| `unrecognizedNodeProcesses` | {'int': 4106} |
| `unrecognizedNodePssKb` | {'int': 4106} |
| `unrecognizedOtherPssKb` | {'int': 4106} |
| `webBotAuthPssKb` | {'int': 4106} |
| `websockifyPssKb` | {'int': 4106} |
| `windowRouterPssKb` | {'int': 4106} |
| `x11vncPssKb` | {'int': 4106} |
| `xfcePanelPssKb` | {'int': 4106} |
| `xfwm4PssKb` | {'int': 4106} |
| `xvfbPssKb` | {'int': 4106} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 874} |
| `kind` | {'str': 874} |
| `source` | {'str': 874} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4106 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
