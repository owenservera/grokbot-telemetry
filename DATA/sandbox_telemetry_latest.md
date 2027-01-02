# sandbox_telemetry_parse — 2027-01-02 10:47:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7628846 lines=10897
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4921 |
| `process_role_sample` | 4921 |
| `store_fuse_start` | 1043 |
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
| `chromeBrowserPssKb` | {'int': 4921} |
| `chromeGpuPssKb` | {'int': 4921} |
| `chromeOtherPssKb` | {'int': 4921} |
| `chromeProcesses` | {'int': 4921} |
| `chromeProfiles` | {'int': 4921} |
| `chromeRendererMaxPssKb` | {'int': 4921} |
| `chromeRendererPssKb` | {'int': 4921} |
| `chromeRenderers` | {'int': 4921} |
| `chromeTabs` | {'int': 4921} |
| `chromeTabsProbedProfiles` | {'int': 4921} |
| `chromeUtilityPssKb` | {'int': 4921} |
| `desktopPssKb` | {'int': 4921} |
| `hostPssKb` | {'int': 4921} |
| `initMode` | {'str': 4921} |
| `kind` | {'str': 4921} |
| `memAvailableKb` | {'int': 4921} |
| `memTotalKb` | {'int': 4921} |
| `memoryTuning` | {'bool': 4921} |
| `otherPssKb` | {'int': 4921} |
| `processes` | {'int': 4921} |
| `pssFallbackProcesses` | {'int': 4921} |
| `pssShmemKb` | {'int': 4921} |
| `shmemKb` | {'int': 4921} |
| `systemdProcesses` | {'int': 4921} |
| `systemdPssKb` | {'int': 4921} |
| `tmpfsDevShmKb` | {'int': 4921} |
| `tmpfsOtherKb` | {'int': 4921} |
| `tmpfsRunKb` | {'int': 4921} |
| `tmpfsRunUserKb` | {'int': 4921} |
| `tmpfsTailnetKb` | {'int': 4921} |
| `tmpfsTotalUsedKb` | {'int': 4921} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4921} |
| `boundedLogPssKb` | {'int': 4921} |
| `boxNodeOtherPssKb` | {'int': 4921} |
| `boxSystemPssKb` | {'int': 4921} |
| `cookiePersistPssKb` | {'int': 4921} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4921} |
| `desktopOtherPssKb` | {'int': 4921} |
| `egressTunnelPssKb` | {'int': 4921} |
| `execDaemonPrimaryPssKb` | {'int': 4921} |
| `execDaemonWindowProcesses` | {'int': 4921} |
| `execDaemonWindowPssKb` | {'int': 4921} |
| `exitWatchPssKb` | {'int': 4921} |
| `kind` | {'str': 4921} |
| `memoryTuning` | {'bool': 4921} |
| `memoryWatchPssKb` | {'int': 4921} |
| `picomPssKb` | {'int': 4921} |
| `playwrightServerPssKb` | {'int': 4921} |
| `playwrightWorkerPssKb` | {'int': 4921} |
| `sandHostPssKb` | {'int': 4921} |
| `sessionSyncPssKb` | {'int': 4921} |
| `storeFusePssKb` | {'int': 4921} |
| `supervisorPssKb` | {'int': 4921} |
| `systemdJournaldPssKb` | {'int': 4921} |
| `systemdOtherPssKb` | {'int': 4921} |
| `trustAnchorsPssKb` | {'int': 4921} |
| `uaGovernorPssKb` | {'int': 4921} |
| `unrecognizedNodeProcesses` | {'int': 4921} |
| `unrecognizedNodePssKb` | {'int': 4921} |
| `unrecognizedOtherPssKb` | {'int': 4921} |
| `webBotAuthPssKb` | {'int': 4921} |
| `websockifyPssKb` | {'int': 4921} |
| `windowRouterPssKb` | {'int': 4921} |
| `x11vncPssKb` | {'int': 4921} |
| `xfcePanelPssKb` | {'int': 4921} |
| `xfwm4PssKb` | {'int': 4921} |
| `xvfbPssKb` | {'int': 4921} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1043} |
| `kind` | {'str': 1043} |
| `source` | {'str': 1043} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4921 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
