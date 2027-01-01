# sandbox_telemetry_parse — 2027-01-01 13:02:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6207610 lines=8872
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4004 |
| `process_role_sample` | 4004 |
| `store_fuse_start` | 852 |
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
| `chromeBrowserPssKb` | {'int': 4004} |
| `chromeGpuPssKb` | {'int': 4004} |
| `chromeOtherPssKb` | {'int': 4004} |
| `chromeProcesses` | {'int': 4004} |
| `chromeProfiles` | {'int': 4004} |
| `chromeRendererMaxPssKb` | {'int': 4004} |
| `chromeRendererPssKb` | {'int': 4004} |
| `chromeRenderers` | {'int': 4004} |
| `chromeTabs` | {'int': 4004} |
| `chromeTabsProbedProfiles` | {'int': 4004} |
| `chromeUtilityPssKb` | {'int': 4004} |
| `desktopPssKb` | {'int': 4004} |
| `hostPssKb` | {'int': 4004} |
| `initMode` | {'str': 4004} |
| `kind` | {'str': 4004} |
| `memAvailableKb` | {'int': 4004} |
| `memTotalKb` | {'int': 4004} |
| `memoryTuning` | {'bool': 4004} |
| `otherPssKb` | {'int': 4004} |
| `processes` | {'int': 4004} |
| `pssFallbackProcesses` | {'int': 4004} |
| `pssShmemKb` | {'int': 4004} |
| `shmemKb` | {'int': 4004} |
| `systemdProcesses` | {'int': 4004} |
| `systemdPssKb` | {'int': 4004} |
| `tmpfsDevShmKb` | {'int': 4004} |
| `tmpfsOtherKb` | {'int': 4004} |
| `tmpfsRunKb` | {'int': 4004} |
| `tmpfsRunUserKb` | {'int': 4004} |
| `tmpfsTailnetKb` | {'int': 4004} |
| `tmpfsTotalUsedKb` | {'int': 4004} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4004} |
| `boundedLogPssKb` | {'int': 4004} |
| `boxNodeOtherPssKb` | {'int': 4004} |
| `boxSystemPssKb` | {'int': 4004} |
| `cookiePersistPssKb` | {'int': 4004} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4004} |
| `desktopOtherPssKb` | {'int': 4004} |
| `egressTunnelPssKb` | {'int': 4004} |
| `execDaemonPrimaryPssKb` | {'int': 4004} |
| `execDaemonWindowProcesses` | {'int': 4004} |
| `execDaemonWindowPssKb` | {'int': 4004} |
| `exitWatchPssKb` | {'int': 4004} |
| `kind` | {'str': 4004} |
| `memoryTuning` | {'bool': 4004} |
| `memoryWatchPssKb` | {'int': 4004} |
| `picomPssKb` | {'int': 4004} |
| `playwrightServerPssKb` | {'int': 4004} |
| `playwrightWorkerPssKb` | {'int': 4004} |
| `sandHostPssKb` | {'int': 4004} |
| `sessionSyncPssKb` | {'int': 4004} |
| `storeFusePssKb` | {'int': 4004} |
| `supervisorPssKb` | {'int': 4004} |
| `systemdJournaldPssKb` | {'int': 4004} |
| `systemdOtherPssKb` | {'int': 4004} |
| `trustAnchorsPssKb` | {'int': 4004} |
| `uaGovernorPssKb` | {'int': 4004} |
| `unrecognizedNodeProcesses` | {'int': 4004} |
| `unrecognizedNodePssKb` | {'int': 4004} |
| `unrecognizedOtherPssKb` | {'int': 4004} |
| `webBotAuthPssKb` | {'int': 4004} |
| `websockifyPssKb` | {'int': 4004} |
| `windowRouterPssKb` | {'int': 4004} |
| `x11vncPssKb` | {'int': 4004} |
| `xfcePanelPssKb` | {'int': 4004} |
| `xfwm4PssKb` | {'int': 4004} |
| `xvfbPssKb` | {'int': 4004} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 852} |
| `kind` | {'str': 852} |
| `source` | {'str': 852} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4004 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
