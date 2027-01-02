# sandbox_telemetry_parse — 2027-01-02 13:33:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7804297 lines=11150
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5034 |
| `process_role_sample` | 5034 |
| `store_fuse_start` | 1070 |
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
| `chromeBrowserPssKb` | {'int': 5034} |
| `chromeGpuPssKb` | {'int': 5034} |
| `chromeOtherPssKb` | {'int': 5034} |
| `chromeProcesses` | {'int': 5034} |
| `chromeProfiles` | {'int': 5034} |
| `chromeRendererMaxPssKb` | {'int': 5034} |
| `chromeRendererPssKb` | {'int': 5034} |
| `chromeRenderers` | {'int': 5034} |
| `chromeTabs` | {'int': 5034} |
| `chromeTabsProbedProfiles` | {'int': 5034} |
| `chromeUtilityPssKb` | {'int': 5034} |
| `desktopPssKb` | {'int': 5034} |
| `hostPssKb` | {'int': 5034} |
| `initMode` | {'str': 5034} |
| `kind` | {'str': 5034} |
| `memAvailableKb` | {'int': 5034} |
| `memTotalKb` | {'int': 5034} |
| `memoryTuning` | {'bool': 5034} |
| `otherPssKb` | {'int': 5034} |
| `processes` | {'int': 5034} |
| `pssFallbackProcesses` | {'int': 5034} |
| `pssShmemKb` | {'int': 5034} |
| `shmemKb` | {'int': 5034} |
| `systemdProcesses` | {'int': 5034} |
| `systemdPssKb` | {'int': 5034} |
| `tmpfsDevShmKb` | {'int': 5034} |
| `tmpfsOtherKb` | {'int': 5034} |
| `tmpfsRunKb` | {'int': 5034} |
| `tmpfsRunUserKb` | {'int': 5034} |
| `tmpfsTailnetKb` | {'int': 5034} |
| `tmpfsTotalUsedKb` | {'int': 5034} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5034} |
| `boundedLogPssKb` | {'int': 5034} |
| `boxNodeOtherPssKb` | {'int': 5034} |
| `boxSystemPssKb` | {'int': 5034} |
| `cookiePersistPssKb` | {'int': 5034} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5034} |
| `desktopOtherPssKb` | {'int': 5034} |
| `egressTunnelPssKb` | {'int': 5034} |
| `execDaemonPrimaryPssKb` | {'int': 5034} |
| `execDaemonWindowProcesses` | {'int': 5034} |
| `execDaemonWindowPssKb` | {'int': 5034} |
| `exitWatchPssKb` | {'int': 5034} |
| `kind` | {'str': 5034} |
| `memoryTuning` | {'bool': 5034} |
| `memoryWatchPssKb` | {'int': 5034} |
| `picomPssKb` | {'int': 5034} |
| `playwrightServerPssKb` | {'int': 5034} |
| `playwrightWorkerPssKb` | {'int': 5034} |
| `sandHostPssKb` | {'int': 5034} |
| `sessionSyncPssKb` | {'int': 5034} |
| `storeFusePssKb` | {'int': 5034} |
| `supervisorPssKb` | {'int': 5034} |
| `systemdJournaldPssKb` | {'int': 5034} |
| `systemdOtherPssKb` | {'int': 5034} |
| `trustAnchorsPssKb` | {'int': 5034} |
| `uaGovernorPssKb` | {'int': 5034} |
| `unrecognizedNodeProcesses` | {'int': 5034} |
| `unrecognizedNodePssKb` | {'int': 5034} |
| `unrecognizedOtherPssKb` | {'int': 5034} |
| `webBotAuthPssKb` | {'int': 5034} |
| `websockifyPssKb` | {'int': 5034} |
| `windowRouterPssKb` | {'int': 5034} |
| `x11vncPssKb` | {'int': 5034} |
| `xfcePanelPssKb` | {'int': 5034} |
| `xfwm4PssKb` | {'int': 5034} |
| `xvfbPssKb` | {'int': 5034} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1070} |
| `kind` | {'str': 1070} |
| `source` | {'str': 1070} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5034 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
