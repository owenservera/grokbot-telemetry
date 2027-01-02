# sandbox_telemetry_parse — 2027-01-02 11:22:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7667648 lines=10953
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4946 |
| `process_role_sample` | 4946 |
| `store_fuse_start` | 1049 |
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
| `chromeBrowserPssKb` | {'int': 4946} |
| `chromeGpuPssKb` | {'int': 4946} |
| `chromeOtherPssKb` | {'int': 4946} |
| `chromeProcesses` | {'int': 4946} |
| `chromeProfiles` | {'int': 4946} |
| `chromeRendererMaxPssKb` | {'int': 4946} |
| `chromeRendererPssKb` | {'int': 4946} |
| `chromeRenderers` | {'int': 4946} |
| `chromeTabs` | {'int': 4946} |
| `chromeTabsProbedProfiles` | {'int': 4946} |
| `chromeUtilityPssKb` | {'int': 4946} |
| `desktopPssKb` | {'int': 4946} |
| `hostPssKb` | {'int': 4946} |
| `initMode` | {'str': 4946} |
| `kind` | {'str': 4946} |
| `memAvailableKb` | {'int': 4946} |
| `memTotalKb` | {'int': 4946} |
| `memoryTuning` | {'bool': 4946} |
| `otherPssKb` | {'int': 4946} |
| `processes` | {'int': 4946} |
| `pssFallbackProcesses` | {'int': 4946} |
| `pssShmemKb` | {'int': 4946} |
| `shmemKb` | {'int': 4946} |
| `systemdProcesses` | {'int': 4946} |
| `systemdPssKb` | {'int': 4946} |
| `tmpfsDevShmKb` | {'int': 4946} |
| `tmpfsOtherKb` | {'int': 4946} |
| `tmpfsRunKb` | {'int': 4946} |
| `tmpfsRunUserKb` | {'int': 4946} |
| `tmpfsTailnetKb` | {'int': 4946} |
| `tmpfsTotalUsedKb` | {'int': 4946} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4946} |
| `boundedLogPssKb` | {'int': 4946} |
| `boxNodeOtherPssKb` | {'int': 4946} |
| `boxSystemPssKb` | {'int': 4946} |
| `cookiePersistPssKb` | {'int': 4946} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4946} |
| `desktopOtherPssKb` | {'int': 4946} |
| `egressTunnelPssKb` | {'int': 4946} |
| `execDaemonPrimaryPssKb` | {'int': 4946} |
| `execDaemonWindowProcesses` | {'int': 4946} |
| `execDaemonWindowPssKb` | {'int': 4946} |
| `exitWatchPssKb` | {'int': 4946} |
| `kind` | {'str': 4946} |
| `memoryTuning` | {'bool': 4946} |
| `memoryWatchPssKb` | {'int': 4946} |
| `picomPssKb` | {'int': 4946} |
| `playwrightServerPssKb` | {'int': 4946} |
| `playwrightWorkerPssKb` | {'int': 4946} |
| `sandHostPssKb` | {'int': 4946} |
| `sessionSyncPssKb` | {'int': 4946} |
| `storeFusePssKb` | {'int': 4946} |
| `supervisorPssKb` | {'int': 4946} |
| `systemdJournaldPssKb` | {'int': 4946} |
| `systemdOtherPssKb` | {'int': 4946} |
| `trustAnchorsPssKb` | {'int': 4946} |
| `uaGovernorPssKb` | {'int': 4946} |
| `unrecognizedNodeProcesses` | {'int': 4946} |
| `unrecognizedNodePssKb` | {'int': 4946} |
| `unrecognizedOtherPssKb` | {'int': 4946} |
| `webBotAuthPssKb` | {'int': 4946} |
| `websockifyPssKb` | {'int': 4946} |
| `windowRouterPssKb` | {'int': 4946} |
| `x11vncPssKb` | {'int': 4946} |
| `xfcePanelPssKb` | {'int': 4946} |
| `xfwm4PssKb` | {'int': 4946} |
| `xvfbPssKb` | {'int': 4946} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1049} |
| `kind` | {'str': 1049} |
| `source` | {'str': 1049} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4946 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
