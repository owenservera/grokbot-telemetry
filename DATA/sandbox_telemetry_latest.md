# sandbox_telemetry_parse — 2027-01-02 13:15:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7787244 lines=11126
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5023 |
| `process_role_sample` | 5023 |
| `store_fuse_start` | 1068 |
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
| `chromeBrowserPssKb` | {'int': 5023} |
| `chromeGpuPssKb` | {'int': 5023} |
| `chromeOtherPssKb` | {'int': 5023} |
| `chromeProcesses` | {'int': 5023} |
| `chromeProfiles` | {'int': 5023} |
| `chromeRendererMaxPssKb` | {'int': 5023} |
| `chromeRendererPssKb` | {'int': 5023} |
| `chromeRenderers` | {'int': 5023} |
| `chromeTabs` | {'int': 5023} |
| `chromeTabsProbedProfiles` | {'int': 5023} |
| `chromeUtilityPssKb` | {'int': 5023} |
| `desktopPssKb` | {'int': 5023} |
| `hostPssKb` | {'int': 5023} |
| `initMode` | {'str': 5023} |
| `kind` | {'str': 5023} |
| `memAvailableKb` | {'int': 5023} |
| `memTotalKb` | {'int': 5023} |
| `memoryTuning` | {'bool': 5023} |
| `otherPssKb` | {'int': 5023} |
| `processes` | {'int': 5023} |
| `pssFallbackProcesses` | {'int': 5023} |
| `pssShmemKb` | {'int': 5023} |
| `shmemKb` | {'int': 5023} |
| `systemdProcesses` | {'int': 5023} |
| `systemdPssKb` | {'int': 5023} |
| `tmpfsDevShmKb` | {'int': 5023} |
| `tmpfsOtherKb` | {'int': 5023} |
| `tmpfsRunKb` | {'int': 5023} |
| `tmpfsRunUserKb` | {'int': 5023} |
| `tmpfsTailnetKb` | {'int': 5023} |
| `tmpfsTotalUsedKb` | {'int': 5023} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5023} |
| `boundedLogPssKb` | {'int': 5023} |
| `boxNodeOtherPssKb` | {'int': 5023} |
| `boxSystemPssKb` | {'int': 5023} |
| `cookiePersistPssKb` | {'int': 5023} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5023} |
| `desktopOtherPssKb` | {'int': 5023} |
| `egressTunnelPssKb` | {'int': 5023} |
| `execDaemonPrimaryPssKb` | {'int': 5023} |
| `execDaemonWindowProcesses` | {'int': 5023} |
| `execDaemonWindowPssKb` | {'int': 5023} |
| `exitWatchPssKb` | {'int': 5023} |
| `kind` | {'str': 5023} |
| `memoryTuning` | {'bool': 5023} |
| `memoryWatchPssKb` | {'int': 5023} |
| `picomPssKb` | {'int': 5023} |
| `playwrightServerPssKb` | {'int': 5023} |
| `playwrightWorkerPssKb` | {'int': 5023} |
| `sandHostPssKb` | {'int': 5023} |
| `sessionSyncPssKb` | {'int': 5023} |
| `storeFusePssKb` | {'int': 5023} |
| `supervisorPssKb` | {'int': 5023} |
| `systemdJournaldPssKb` | {'int': 5023} |
| `systemdOtherPssKb` | {'int': 5023} |
| `trustAnchorsPssKb` | {'int': 5023} |
| `uaGovernorPssKb` | {'int': 5023} |
| `unrecognizedNodeProcesses` | {'int': 5023} |
| `unrecognizedNodePssKb` | {'int': 5023} |
| `unrecognizedOtherPssKb` | {'int': 5023} |
| `webBotAuthPssKb` | {'int': 5023} |
| `websockifyPssKb` | {'int': 5023} |
| `windowRouterPssKb` | {'int': 5023} |
| `x11vncPssKb` | {'int': 5023} |
| `xfcePanelPssKb` | {'int': 5023} |
| `xfwm4PssKb` | {'int': 5023} |
| `xvfbPssKb` | {'int': 5023} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1068} |
| `kind` | {'str': 1068} |
| `source` | {'str': 1068} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5023 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
