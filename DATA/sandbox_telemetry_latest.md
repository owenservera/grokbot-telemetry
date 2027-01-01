# sandbox_telemetry_parse — 2027-01-01 14:58:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6331618 lines=9049
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4084 |
| `process_role_sample` | 4084 |
| `store_fuse_start` | 869 |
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
| `chromeBrowserPssKb` | {'int': 4084} |
| `chromeGpuPssKb` | {'int': 4084} |
| `chromeOtherPssKb` | {'int': 4084} |
| `chromeProcesses` | {'int': 4084} |
| `chromeProfiles` | {'int': 4084} |
| `chromeRendererMaxPssKb` | {'int': 4084} |
| `chromeRendererPssKb` | {'int': 4084} |
| `chromeRenderers` | {'int': 4084} |
| `chromeTabs` | {'int': 4084} |
| `chromeTabsProbedProfiles` | {'int': 4084} |
| `chromeUtilityPssKb` | {'int': 4084} |
| `desktopPssKb` | {'int': 4084} |
| `hostPssKb` | {'int': 4084} |
| `initMode` | {'str': 4084} |
| `kind` | {'str': 4084} |
| `memAvailableKb` | {'int': 4084} |
| `memTotalKb` | {'int': 4084} |
| `memoryTuning` | {'bool': 4084} |
| `otherPssKb` | {'int': 4084} |
| `processes` | {'int': 4084} |
| `pssFallbackProcesses` | {'int': 4084} |
| `pssShmemKb` | {'int': 4084} |
| `shmemKb` | {'int': 4084} |
| `systemdProcesses` | {'int': 4084} |
| `systemdPssKb` | {'int': 4084} |
| `tmpfsDevShmKb` | {'int': 4084} |
| `tmpfsOtherKb` | {'int': 4084} |
| `tmpfsRunKb` | {'int': 4084} |
| `tmpfsRunUserKb` | {'int': 4084} |
| `tmpfsTailnetKb` | {'int': 4084} |
| `tmpfsTotalUsedKb` | {'int': 4084} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4084} |
| `boundedLogPssKb` | {'int': 4084} |
| `boxNodeOtherPssKb` | {'int': 4084} |
| `boxSystemPssKb` | {'int': 4084} |
| `cookiePersistPssKb` | {'int': 4084} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4084} |
| `desktopOtherPssKb` | {'int': 4084} |
| `egressTunnelPssKb` | {'int': 4084} |
| `execDaemonPrimaryPssKb` | {'int': 4084} |
| `execDaemonWindowProcesses` | {'int': 4084} |
| `execDaemonWindowPssKb` | {'int': 4084} |
| `exitWatchPssKb` | {'int': 4084} |
| `kind` | {'str': 4084} |
| `memoryTuning` | {'bool': 4084} |
| `memoryWatchPssKb` | {'int': 4084} |
| `picomPssKb` | {'int': 4084} |
| `playwrightServerPssKb` | {'int': 4084} |
| `playwrightWorkerPssKb` | {'int': 4084} |
| `sandHostPssKb` | {'int': 4084} |
| `sessionSyncPssKb` | {'int': 4084} |
| `storeFusePssKb` | {'int': 4084} |
| `supervisorPssKb` | {'int': 4084} |
| `systemdJournaldPssKb` | {'int': 4084} |
| `systemdOtherPssKb` | {'int': 4084} |
| `trustAnchorsPssKb` | {'int': 4084} |
| `uaGovernorPssKb` | {'int': 4084} |
| `unrecognizedNodeProcesses` | {'int': 4084} |
| `unrecognizedNodePssKb` | {'int': 4084} |
| `unrecognizedOtherPssKb` | {'int': 4084} |
| `webBotAuthPssKb` | {'int': 4084} |
| `websockifyPssKb` | {'int': 4084} |
| `windowRouterPssKb` | {'int': 4084} |
| `x11vncPssKb` | {'int': 4084} |
| `xfcePanelPssKb` | {'int': 4084} |
| `xfwm4PssKb` | {'int': 4084} |
| `xvfbPssKb` | {'int': 4084} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 869} |
| `kind` | {'str': 869} |
| `source` | {'str': 869} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4084 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
