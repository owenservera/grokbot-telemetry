# sandbox_telemetry_parse — 2027-01-02 14:23:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7849549 lines=11218
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5063 |
| `process_role_sample` | 5063 |
| `store_fuse_start` | 1080 |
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
| `chromeBrowserPssKb` | {'int': 5063} |
| `chromeGpuPssKb` | {'int': 5063} |
| `chromeOtherPssKb` | {'int': 5063} |
| `chromeProcesses` | {'int': 5063} |
| `chromeProfiles` | {'int': 5063} |
| `chromeRendererMaxPssKb` | {'int': 5063} |
| `chromeRendererPssKb` | {'int': 5063} |
| `chromeRenderers` | {'int': 5063} |
| `chromeTabs` | {'int': 5063} |
| `chromeTabsProbedProfiles` | {'int': 5063} |
| `chromeUtilityPssKb` | {'int': 5063} |
| `desktopPssKb` | {'int': 5063} |
| `hostPssKb` | {'int': 5063} |
| `initMode` | {'str': 5063} |
| `kind` | {'str': 5063} |
| `memAvailableKb` | {'int': 5063} |
| `memTotalKb` | {'int': 5063} |
| `memoryTuning` | {'bool': 5063} |
| `otherPssKb` | {'int': 5063} |
| `processes` | {'int': 5063} |
| `pssFallbackProcesses` | {'int': 5063} |
| `pssShmemKb` | {'int': 5063} |
| `shmemKb` | {'int': 5063} |
| `systemdProcesses` | {'int': 5063} |
| `systemdPssKb` | {'int': 5063} |
| `tmpfsDevShmKb` | {'int': 5063} |
| `tmpfsOtherKb` | {'int': 5063} |
| `tmpfsRunKb` | {'int': 5063} |
| `tmpfsRunUserKb` | {'int': 5063} |
| `tmpfsTailnetKb` | {'int': 5063} |
| `tmpfsTotalUsedKb` | {'int': 5063} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5063} |
| `boundedLogPssKb` | {'int': 5063} |
| `boxNodeOtherPssKb` | {'int': 5063} |
| `boxSystemPssKb` | {'int': 5063} |
| `cookiePersistPssKb` | {'int': 5063} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5063} |
| `desktopOtherPssKb` | {'int': 5063} |
| `egressTunnelPssKb` | {'int': 5063} |
| `execDaemonPrimaryPssKb` | {'int': 5063} |
| `execDaemonWindowProcesses` | {'int': 5063} |
| `execDaemonWindowPssKb` | {'int': 5063} |
| `exitWatchPssKb` | {'int': 5063} |
| `kind` | {'str': 5063} |
| `memoryTuning` | {'bool': 5063} |
| `memoryWatchPssKb` | {'int': 5063} |
| `picomPssKb` | {'int': 5063} |
| `playwrightServerPssKb` | {'int': 5063} |
| `playwrightWorkerPssKb` | {'int': 5063} |
| `sandHostPssKb` | {'int': 5063} |
| `sessionSyncPssKb` | {'int': 5063} |
| `storeFusePssKb` | {'int': 5063} |
| `supervisorPssKb` | {'int': 5063} |
| `systemdJournaldPssKb` | {'int': 5063} |
| `systemdOtherPssKb` | {'int': 5063} |
| `trustAnchorsPssKb` | {'int': 5063} |
| `uaGovernorPssKb` | {'int': 5063} |
| `unrecognizedNodeProcesses` | {'int': 5063} |
| `unrecognizedNodePssKb` | {'int': 5063} |
| `unrecognizedOtherPssKb` | {'int': 5063} |
| `webBotAuthPssKb` | {'int': 5063} |
| `websockifyPssKb` | {'int': 5063} |
| `windowRouterPssKb` | {'int': 5063} |
| `x11vncPssKb` | {'int': 5063} |
| `xfcePanelPssKb` | {'int': 5063} |
| `xfwm4PssKb` | {'int': 5063} |
| `xvfbPssKb` | {'int': 5063} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1080} |
| `kind` | {'str': 1080} |
| `source` | {'str': 1080} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5063 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
