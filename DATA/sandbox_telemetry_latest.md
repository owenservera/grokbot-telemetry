# sandbox_telemetry_parse — 2027-01-02 00:46:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6964101 lines=9952
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4492 |
| `process_role_sample` | 4492 |
| `store_fuse_start` | 956 |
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
| `chromeBrowserPssKb` | {'int': 4492} |
| `chromeGpuPssKb` | {'int': 4492} |
| `chromeOtherPssKb` | {'int': 4492} |
| `chromeProcesses` | {'int': 4492} |
| `chromeProfiles` | {'int': 4492} |
| `chromeRendererMaxPssKb` | {'int': 4492} |
| `chromeRendererPssKb` | {'int': 4492} |
| `chromeRenderers` | {'int': 4492} |
| `chromeTabs` | {'int': 4492} |
| `chromeTabsProbedProfiles` | {'int': 4492} |
| `chromeUtilityPssKb` | {'int': 4492} |
| `desktopPssKb` | {'int': 4492} |
| `hostPssKb` | {'int': 4492} |
| `initMode` | {'str': 4492} |
| `kind` | {'str': 4492} |
| `memAvailableKb` | {'int': 4492} |
| `memTotalKb` | {'int': 4492} |
| `memoryTuning` | {'bool': 4492} |
| `otherPssKb` | {'int': 4492} |
| `processes` | {'int': 4492} |
| `pssFallbackProcesses` | {'int': 4492} |
| `pssShmemKb` | {'int': 4492} |
| `shmemKb` | {'int': 4492} |
| `systemdProcesses` | {'int': 4492} |
| `systemdPssKb` | {'int': 4492} |
| `tmpfsDevShmKb` | {'int': 4492} |
| `tmpfsOtherKb` | {'int': 4492} |
| `tmpfsRunKb` | {'int': 4492} |
| `tmpfsRunUserKb` | {'int': 4492} |
| `tmpfsTailnetKb` | {'int': 4492} |
| `tmpfsTotalUsedKb` | {'int': 4492} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4492} |
| `boundedLogPssKb` | {'int': 4492} |
| `boxNodeOtherPssKb` | {'int': 4492} |
| `boxSystemPssKb` | {'int': 4492} |
| `cookiePersistPssKb` | {'int': 4492} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4492} |
| `desktopOtherPssKb` | {'int': 4492} |
| `egressTunnelPssKb` | {'int': 4492} |
| `execDaemonPrimaryPssKb` | {'int': 4492} |
| `execDaemonWindowProcesses` | {'int': 4492} |
| `execDaemonWindowPssKb` | {'int': 4492} |
| `exitWatchPssKb` | {'int': 4492} |
| `kind` | {'str': 4492} |
| `memoryTuning` | {'bool': 4492} |
| `memoryWatchPssKb` | {'int': 4492} |
| `picomPssKb` | {'int': 4492} |
| `playwrightServerPssKb` | {'int': 4492} |
| `playwrightWorkerPssKb` | {'int': 4492} |
| `sandHostPssKb` | {'int': 4492} |
| `sessionSyncPssKb` | {'int': 4492} |
| `storeFusePssKb` | {'int': 4492} |
| `supervisorPssKb` | {'int': 4492} |
| `systemdJournaldPssKb` | {'int': 4492} |
| `systemdOtherPssKb` | {'int': 4492} |
| `trustAnchorsPssKb` | {'int': 4492} |
| `uaGovernorPssKb` | {'int': 4492} |
| `unrecognizedNodeProcesses` | {'int': 4492} |
| `unrecognizedNodePssKb` | {'int': 4492} |
| `unrecognizedOtherPssKb` | {'int': 4492} |
| `webBotAuthPssKb` | {'int': 4492} |
| `websockifyPssKb` | {'int': 4492} |
| `windowRouterPssKb` | {'int': 4492} |
| `x11vncPssKb` | {'int': 4492} |
| `xfcePanelPssKb` | {'int': 4492} |
| `xfwm4PssKb` | {'int': 4492} |
| `xvfbPssKb` | {'int': 4492} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 956} |
| `kind` | {'str': 956} |
| `source` | {'str': 956} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4492 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
