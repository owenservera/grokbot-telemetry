# sandbox_telemetry_parse — 2027-01-01 10:18:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6042913 lines=8632
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3898 |
| `process_role_sample` | 3898 |
| `store_fuse_start` | 824 |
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
| `chromeBrowserPssKb` | {'int': 3898} |
| `chromeGpuPssKb` | {'int': 3898} |
| `chromeOtherPssKb` | {'int': 3898} |
| `chromeProcesses` | {'int': 3898} |
| `chromeProfiles` | {'int': 3898} |
| `chromeRendererMaxPssKb` | {'int': 3898} |
| `chromeRendererPssKb` | {'int': 3898} |
| `chromeRenderers` | {'int': 3898} |
| `chromeTabs` | {'int': 3898} |
| `chromeTabsProbedProfiles` | {'int': 3898} |
| `chromeUtilityPssKb` | {'int': 3898} |
| `desktopPssKb` | {'int': 3898} |
| `hostPssKb` | {'int': 3898} |
| `initMode` | {'str': 3898} |
| `kind` | {'str': 3898} |
| `memAvailableKb` | {'int': 3898} |
| `memTotalKb` | {'int': 3898} |
| `memoryTuning` | {'bool': 3898} |
| `otherPssKb` | {'int': 3898} |
| `processes` | {'int': 3898} |
| `pssFallbackProcesses` | {'int': 3898} |
| `pssShmemKb` | {'int': 3898} |
| `shmemKb` | {'int': 3898} |
| `systemdProcesses` | {'int': 3898} |
| `systemdPssKb` | {'int': 3898} |
| `tmpfsDevShmKb` | {'int': 3898} |
| `tmpfsOtherKb` | {'int': 3898} |
| `tmpfsRunKb` | {'int': 3898} |
| `tmpfsRunUserKb` | {'int': 3898} |
| `tmpfsTailnetKb` | {'int': 3898} |
| `tmpfsTotalUsedKb` | {'int': 3898} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3898} |
| `boundedLogPssKb` | {'int': 3898} |
| `boxNodeOtherPssKb` | {'int': 3898} |
| `boxSystemPssKb` | {'int': 3898} |
| `cookiePersistPssKb` | {'int': 3898} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3898} |
| `desktopOtherPssKb` | {'int': 3898} |
| `egressTunnelPssKb` | {'int': 3898} |
| `execDaemonPrimaryPssKb` | {'int': 3898} |
| `execDaemonWindowProcesses` | {'int': 3898} |
| `execDaemonWindowPssKb` | {'int': 3898} |
| `exitWatchPssKb` | {'int': 3898} |
| `kind` | {'str': 3898} |
| `memoryTuning` | {'bool': 3898} |
| `memoryWatchPssKb` | {'int': 3898} |
| `picomPssKb` | {'int': 3898} |
| `playwrightServerPssKb` | {'int': 3898} |
| `playwrightWorkerPssKb` | {'int': 3898} |
| `sandHostPssKb` | {'int': 3898} |
| `sessionSyncPssKb` | {'int': 3898} |
| `storeFusePssKb` | {'int': 3898} |
| `supervisorPssKb` | {'int': 3898} |
| `systemdJournaldPssKb` | {'int': 3898} |
| `systemdOtherPssKb` | {'int': 3898} |
| `trustAnchorsPssKb` | {'int': 3898} |
| `uaGovernorPssKb` | {'int': 3898} |
| `unrecognizedNodeProcesses` | {'int': 3898} |
| `unrecognizedNodePssKb` | {'int': 3898} |
| `unrecognizedOtherPssKb` | {'int': 3898} |
| `webBotAuthPssKb` | {'int': 3898} |
| `websockifyPssKb` | {'int': 3898} |
| `windowRouterPssKb` | {'int': 3898} |
| `x11vncPssKb` | {'int': 3898} |
| `xfcePanelPssKb` | {'int': 3898} |
| `xfwm4PssKb` | {'int': 3898} |
| `xvfbPssKb` | {'int': 3898} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 824} |
| `kind` | {'str': 824} |
| `source` | {'str': 824} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3898 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
