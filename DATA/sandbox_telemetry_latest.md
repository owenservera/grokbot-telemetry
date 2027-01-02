# sandbox_telemetry_parse — 2027-01-02 12:39:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7754633 lines=11079
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5002 |
| `process_role_sample` | 5002 |
| `store_fuse_start` | 1063 |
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
| `chromeBrowserPssKb` | {'int': 5002} |
| `chromeGpuPssKb` | {'int': 5002} |
| `chromeOtherPssKb` | {'int': 5002} |
| `chromeProcesses` | {'int': 5002} |
| `chromeProfiles` | {'int': 5002} |
| `chromeRendererMaxPssKb` | {'int': 5002} |
| `chromeRendererPssKb` | {'int': 5002} |
| `chromeRenderers` | {'int': 5002} |
| `chromeTabs` | {'int': 5002} |
| `chromeTabsProbedProfiles` | {'int': 5002} |
| `chromeUtilityPssKb` | {'int': 5002} |
| `desktopPssKb` | {'int': 5002} |
| `hostPssKb` | {'int': 5002} |
| `initMode` | {'str': 5002} |
| `kind` | {'str': 5002} |
| `memAvailableKb` | {'int': 5002} |
| `memTotalKb` | {'int': 5002} |
| `memoryTuning` | {'bool': 5002} |
| `otherPssKb` | {'int': 5002} |
| `processes` | {'int': 5002} |
| `pssFallbackProcesses` | {'int': 5002} |
| `pssShmemKb` | {'int': 5002} |
| `shmemKb` | {'int': 5002} |
| `systemdProcesses` | {'int': 5002} |
| `systemdPssKb` | {'int': 5002} |
| `tmpfsDevShmKb` | {'int': 5002} |
| `tmpfsOtherKb` | {'int': 5002} |
| `tmpfsRunKb` | {'int': 5002} |
| `tmpfsRunUserKb` | {'int': 5002} |
| `tmpfsTailnetKb` | {'int': 5002} |
| `tmpfsTotalUsedKb` | {'int': 5002} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5002} |
| `boundedLogPssKb` | {'int': 5002} |
| `boxNodeOtherPssKb` | {'int': 5002} |
| `boxSystemPssKb` | {'int': 5002} |
| `cookiePersistPssKb` | {'int': 5002} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5002} |
| `desktopOtherPssKb` | {'int': 5002} |
| `egressTunnelPssKb` | {'int': 5002} |
| `execDaemonPrimaryPssKb` | {'int': 5002} |
| `execDaemonWindowProcesses` | {'int': 5002} |
| `execDaemonWindowPssKb` | {'int': 5002} |
| `exitWatchPssKb` | {'int': 5002} |
| `kind` | {'str': 5002} |
| `memoryTuning` | {'bool': 5002} |
| `memoryWatchPssKb` | {'int': 5002} |
| `picomPssKb` | {'int': 5002} |
| `playwrightServerPssKb` | {'int': 5002} |
| `playwrightWorkerPssKb` | {'int': 5002} |
| `sandHostPssKb` | {'int': 5002} |
| `sessionSyncPssKb` | {'int': 5002} |
| `storeFusePssKb` | {'int': 5002} |
| `supervisorPssKb` | {'int': 5002} |
| `systemdJournaldPssKb` | {'int': 5002} |
| `systemdOtherPssKb` | {'int': 5002} |
| `trustAnchorsPssKb` | {'int': 5002} |
| `uaGovernorPssKb` | {'int': 5002} |
| `unrecognizedNodeProcesses` | {'int': 5002} |
| `unrecognizedNodePssKb` | {'int': 5002} |
| `unrecognizedOtherPssKb` | {'int': 5002} |
| `webBotAuthPssKb` | {'int': 5002} |
| `websockifyPssKb` | {'int': 5002} |
| `windowRouterPssKb` | {'int': 5002} |
| `x11vncPssKb` | {'int': 5002} |
| `xfcePanelPssKb` | {'int': 5002} |
| `xfwm4PssKb` | {'int': 5002} |
| `xvfbPssKb` | {'int': 5002} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1063} |
| `kind` | {'str': 1063} |
| `source` | {'str': 1063} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5002 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
