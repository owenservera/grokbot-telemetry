# sandbox_telemetry_parse — 2027-01-02 06:09:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7317505 lines=10456
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4720 |
| `process_role_sample` | 4720 |
| `store_fuse_start` | 1004 |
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
| `chromeBrowserPssKb` | {'int': 4720} |
| `chromeGpuPssKb` | {'int': 4720} |
| `chromeOtherPssKb` | {'int': 4720} |
| `chromeProcesses` | {'int': 4720} |
| `chromeProfiles` | {'int': 4720} |
| `chromeRendererMaxPssKb` | {'int': 4720} |
| `chromeRendererPssKb` | {'int': 4720} |
| `chromeRenderers` | {'int': 4720} |
| `chromeTabs` | {'int': 4720} |
| `chromeTabsProbedProfiles` | {'int': 4720} |
| `chromeUtilityPssKb` | {'int': 4720} |
| `desktopPssKb` | {'int': 4720} |
| `hostPssKb` | {'int': 4720} |
| `initMode` | {'str': 4720} |
| `kind` | {'str': 4720} |
| `memAvailableKb` | {'int': 4720} |
| `memTotalKb` | {'int': 4720} |
| `memoryTuning` | {'bool': 4720} |
| `otherPssKb` | {'int': 4720} |
| `processes` | {'int': 4720} |
| `pssFallbackProcesses` | {'int': 4720} |
| `pssShmemKb` | {'int': 4720} |
| `shmemKb` | {'int': 4720} |
| `systemdProcesses` | {'int': 4720} |
| `systemdPssKb` | {'int': 4720} |
| `tmpfsDevShmKb` | {'int': 4720} |
| `tmpfsOtherKb` | {'int': 4720} |
| `tmpfsRunKb` | {'int': 4720} |
| `tmpfsRunUserKb` | {'int': 4720} |
| `tmpfsTailnetKb` | {'int': 4720} |
| `tmpfsTotalUsedKb` | {'int': 4720} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4720} |
| `boundedLogPssKb` | {'int': 4720} |
| `boxNodeOtherPssKb` | {'int': 4720} |
| `boxSystemPssKb` | {'int': 4720} |
| `cookiePersistPssKb` | {'int': 4720} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4720} |
| `desktopOtherPssKb` | {'int': 4720} |
| `egressTunnelPssKb` | {'int': 4720} |
| `execDaemonPrimaryPssKb` | {'int': 4720} |
| `execDaemonWindowProcesses` | {'int': 4720} |
| `execDaemonWindowPssKb` | {'int': 4720} |
| `exitWatchPssKb` | {'int': 4720} |
| `kind` | {'str': 4720} |
| `memoryTuning` | {'bool': 4720} |
| `memoryWatchPssKb` | {'int': 4720} |
| `picomPssKb` | {'int': 4720} |
| `playwrightServerPssKb` | {'int': 4720} |
| `playwrightWorkerPssKb` | {'int': 4720} |
| `sandHostPssKb` | {'int': 4720} |
| `sessionSyncPssKb` | {'int': 4720} |
| `storeFusePssKb` | {'int': 4720} |
| `supervisorPssKb` | {'int': 4720} |
| `systemdJournaldPssKb` | {'int': 4720} |
| `systemdOtherPssKb` | {'int': 4720} |
| `trustAnchorsPssKb` | {'int': 4720} |
| `uaGovernorPssKb` | {'int': 4720} |
| `unrecognizedNodeProcesses` | {'int': 4720} |
| `unrecognizedNodePssKb` | {'int': 4720} |
| `unrecognizedOtherPssKb` | {'int': 4720} |
| `webBotAuthPssKb` | {'int': 4720} |
| `websockifyPssKb` | {'int': 4720} |
| `windowRouterPssKb` | {'int': 4720} |
| `x11vncPssKb` | {'int': 4720} |
| `xfcePanelPssKb` | {'int': 4720} |
| `xfwm4PssKb` | {'int': 4720} |
| `xvfbPssKb` | {'int': 4720} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1004} |
| `kind` | {'str': 1004} |
| `source` | {'str': 1004} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4720 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
