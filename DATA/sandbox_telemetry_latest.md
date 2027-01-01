# sandbox_telemetry_parse — 2027-01-01 22:27:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6816927 lines=9743
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4397 |
| `process_role_sample` | 4397 |
| `store_fuse_start` | 937 |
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
| `chromeBrowserPssKb` | {'int': 4397} |
| `chromeGpuPssKb` | {'int': 4397} |
| `chromeOtherPssKb` | {'int': 4397} |
| `chromeProcesses` | {'int': 4397} |
| `chromeProfiles` | {'int': 4397} |
| `chromeRendererMaxPssKb` | {'int': 4397} |
| `chromeRendererPssKb` | {'int': 4397} |
| `chromeRenderers` | {'int': 4397} |
| `chromeTabs` | {'int': 4397} |
| `chromeTabsProbedProfiles` | {'int': 4397} |
| `chromeUtilityPssKb` | {'int': 4397} |
| `desktopPssKb` | {'int': 4397} |
| `hostPssKb` | {'int': 4397} |
| `initMode` | {'str': 4397} |
| `kind` | {'str': 4397} |
| `memAvailableKb` | {'int': 4397} |
| `memTotalKb` | {'int': 4397} |
| `memoryTuning` | {'bool': 4397} |
| `otherPssKb` | {'int': 4397} |
| `processes` | {'int': 4397} |
| `pssFallbackProcesses` | {'int': 4397} |
| `pssShmemKb` | {'int': 4397} |
| `shmemKb` | {'int': 4397} |
| `systemdProcesses` | {'int': 4397} |
| `systemdPssKb` | {'int': 4397} |
| `tmpfsDevShmKb` | {'int': 4397} |
| `tmpfsOtherKb` | {'int': 4397} |
| `tmpfsRunKb` | {'int': 4397} |
| `tmpfsRunUserKb` | {'int': 4397} |
| `tmpfsTailnetKb` | {'int': 4397} |
| `tmpfsTotalUsedKb` | {'int': 4397} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4397} |
| `boundedLogPssKb` | {'int': 4397} |
| `boxNodeOtherPssKb` | {'int': 4397} |
| `boxSystemPssKb` | {'int': 4397} |
| `cookiePersistPssKb` | {'int': 4397} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4397} |
| `desktopOtherPssKb` | {'int': 4397} |
| `egressTunnelPssKb` | {'int': 4397} |
| `execDaemonPrimaryPssKb` | {'int': 4397} |
| `execDaemonWindowProcesses` | {'int': 4397} |
| `execDaemonWindowPssKb` | {'int': 4397} |
| `exitWatchPssKb` | {'int': 4397} |
| `kind` | {'str': 4397} |
| `memoryTuning` | {'bool': 4397} |
| `memoryWatchPssKb` | {'int': 4397} |
| `picomPssKb` | {'int': 4397} |
| `playwrightServerPssKb` | {'int': 4397} |
| `playwrightWorkerPssKb` | {'int': 4397} |
| `sandHostPssKb` | {'int': 4397} |
| `sessionSyncPssKb` | {'int': 4397} |
| `storeFusePssKb` | {'int': 4397} |
| `supervisorPssKb` | {'int': 4397} |
| `systemdJournaldPssKb` | {'int': 4397} |
| `systemdOtherPssKb` | {'int': 4397} |
| `trustAnchorsPssKb` | {'int': 4397} |
| `uaGovernorPssKb` | {'int': 4397} |
| `unrecognizedNodeProcesses` | {'int': 4397} |
| `unrecognizedNodePssKb` | {'int': 4397} |
| `unrecognizedOtherPssKb` | {'int': 4397} |
| `webBotAuthPssKb` | {'int': 4397} |
| `websockifyPssKb` | {'int': 4397} |
| `windowRouterPssKb` | {'int': 4397} |
| `x11vncPssKb` | {'int': 4397} |
| `xfcePanelPssKb` | {'int': 4397} |
| `xfwm4PssKb` | {'int': 4397} |
| `xvfbPssKb` | {'int': 4397} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 937} |
| `kind` | {'str': 937} |
| `source` | {'str': 937} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4397 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
