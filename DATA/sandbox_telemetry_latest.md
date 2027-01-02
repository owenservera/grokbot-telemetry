# sandbox_telemetry_parse — 2027-01-02 05:38:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7286393 lines=10410
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4700 |
| `process_role_sample` | 4700 |
| `store_fuse_start` | 998 |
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
| `chromeBrowserPssKb` | {'int': 4700} |
| `chromeGpuPssKb` | {'int': 4700} |
| `chromeOtherPssKb` | {'int': 4700} |
| `chromeProcesses` | {'int': 4700} |
| `chromeProfiles` | {'int': 4700} |
| `chromeRendererMaxPssKb` | {'int': 4700} |
| `chromeRendererPssKb` | {'int': 4700} |
| `chromeRenderers` | {'int': 4700} |
| `chromeTabs` | {'int': 4700} |
| `chromeTabsProbedProfiles` | {'int': 4700} |
| `chromeUtilityPssKb` | {'int': 4700} |
| `desktopPssKb` | {'int': 4700} |
| `hostPssKb` | {'int': 4700} |
| `initMode` | {'str': 4700} |
| `kind` | {'str': 4700} |
| `memAvailableKb` | {'int': 4700} |
| `memTotalKb` | {'int': 4700} |
| `memoryTuning` | {'bool': 4700} |
| `otherPssKb` | {'int': 4700} |
| `processes` | {'int': 4700} |
| `pssFallbackProcesses` | {'int': 4700} |
| `pssShmemKb` | {'int': 4700} |
| `shmemKb` | {'int': 4700} |
| `systemdProcesses` | {'int': 4700} |
| `systemdPssKb` | {'int': 4700} |
| `tmpfsDevShmKb` | {'int': 4700} |
| `tmpfsOtherKb` | {'int': 4700} |
| `tmpfsRunKb` | {'int': 4700} |
| `tmpfsRunUserKb` | {'int': 4700} |
| `tmpfsTailnetKb` | {'int': 4700} |
| `tmpfsTotalUsedKb` | {'int': 4700} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4700} |
| `boundedLogPssKb` | {'int': 4700} |
| `boxNodeOtherPssKb` | {'int': 4700} |
| `boxSystemPssKb` | {'int': 4700} |
| `cookiePersistPssKb` | {'int': 4700} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4700} |
| `desktopOtherPssKb` | {'int': 4700} |
| `egressTunnelPssKb` | {'int': 4700} |
| `execDaemonPrimaryPssKb` | {'int': 4700} |
| `execDaemonWindowProcesses` | {'int': 4700} |
| `execDaemonWindowPssKb` | {'int': 4700} |
| `exitWatchPssKb` | {'int': 4700} |
| `kind` | {'str': 4700} |
| `memoryTuning` | {'bool': 4700} |
| `memoryWatchPssKb` | {'int': 4700} |
| `picomPssKb` | {'int': 4700} |
| `playwrightServerPssKb` | {'int': 4700} |
| `playwrightWorkerPssKb` | {'int': 4700} |
| `sandHostPssKb` | {'int': 4700} |
| `sessionSyncPssKb` | {'int': 4700} |
| `storeFusePssKb` | {'int': 4700} |
| `supervisorPssKb` | {'int': 4700} |
| `systemdJournaldPssKb` | {'int': 4700} |
| `systemdOtherPssKb` | {'int': 4700} |
| `trustAnchorsPssKb` | {'int': 4700} |
| `uaGovernorPssKb` | {'int': 4700} |
| `unrecognizedNodeProcesses` | {'int': 4700} |
| `unrecognizedNodePssKb` | {'int': 4700} |
| `unrecognizedOtherPssKb` | {'int': 4700} |
| `webBotAuthPssKb` | {'int': 4700} |
| `websockifyPssKb` | {'int': 4700} |
| `windowRouterPssKb` | {'int': 4700} |
| `x11vncPssKb` | {'int': 4700} |
| `xfcePanelPssKb` | {'int': 4700} |
| `xfwm4PssKb` | {'int': 4700} |
| `xvfbPssKb` | {'int': 4700} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 998} |
| `kind` | {'str': 998} |
| `source` | {'str': 998} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4700 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
