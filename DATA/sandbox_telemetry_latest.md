# sandbox_telemetry_parse — 2026-12-29 15:32:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1678777 lines=2397
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1083 |
| `process_role_sample` | 1083 |
| `store_fuse_start` | 223 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1083} |
| `chromeGpuPssKb` | {'int': 1083} |
| `chromeOtherPssKb` | {'int': 1083} |
| `chromeProcesses` | {'int': 1083} |
| `chromeProfiles` | {'int': 1083} |
| `chromeRendererMaxPssKb` | {'int': 1083} |
| `chromeRendererPssKb` | {'int': 1083} |
| `chromeRenderers` | {'int': 1083} |
| `chromeTabs` | {'int': 1083} |
| `chromeTabsProbedProfiles` | {'int': 1083} |
| `chromeUtilityPssKb` | {'int': 1083} |
| `desktopPssKb` | {'int': 1083} |
| `hostPssKb` | {'int': 1083} |
| `initMode` | {'str': 1083} |
| `kind` | {'str': 1083} |
| `memAvailableKb` | {'int': 1083} |
| `memTotalKb` | {'int': 1083} |
| `memoryTuning` | {'bool': 1083} |
| `otherPssKb` | {'int': 1083} |
| `processes` | {'int': 1083} |
| `pssFallbackProcesses` | {'int': 1083} |
| `pssShmemKb` | {'int': 1083} |
| `shmemKb` | {'int': 1083} |
| `systemdProcesses` | {'int': 1083} |
| `systemdPssKb` | {'int': 1083} |
| `tmpfsDevShmKb` | {'int': 1083} |
| `tmpfsOtherKb` | {'int': 1083} |
| `tmpfsRunKb` | {'int': 1083} |
| `tmpfsRunUserKb` | {'int': 1083} |
| `tmpfsTailnetKb` | {'int': 1083} |
| `tmpfsTotalUsedKb` | {'int': 1083} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1083} |
| `boundedLogPssKb` | {'int': 1083} |
| `boxNodeOtherPssKb` | {'int': 1083} |
| `boxSystemPssKb` | {'int': 1083} |
| `cookiePersistPssKb` | {'int': 1083} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1083} |
| `desktopOtherPssKb` | {'int': 1083} |
| `egressTunnelPssKb` | {'int': 1083} |
| `execDaemonPrimaryPssKb` | {'int': 1083} |
| `execDaemonWindowProcesses` | {'int': 1083} |
| `execDaemonWindowPssKb` | {'int': 1083} |
| `exitWatchPssKb` | {'int': 1083} |
| `kind` | {'str': 1083} |
| `memoryTuning` | {'bool': 1083} |
| `memoryWatchPssKb` | {'int': 1083} |
| `picomPssKb` | {'int': 1083} |
| `playwrightServerPssKb` | {'int': 1083} |
| `playwrightWorkerPssKb` | {'int': 1083} |
| `sandHostPssKb` | {'int': 1083} |
| `sessionSyncPssKb` | {'int': 1083} |
| `storeFusePssKb` | {'int': 1083} |
| `supervisorPssKb` | {'int': 1083} |
| `systemdJournaldPssKb` | {'int': 1083} |
| `systemdOtherPssKb` | {'int': 1083} |
| `trustAnchorsPssKb` | {'int': 1083} |
| `uaGovernorPssKb` | {'int': 1083} |
| `unrecognizedNodeProcesses` | {'int': 1083} |
| `unrecognizedNodePssKb` | {'int': 1083} |
| `unrecognizedOtherPssKb` | {'int': 1083} |
| `webBotAuthPssKb` | {'int': 1083} |
| `websockifyPssKb` | {'int': 1083} |
| `windowRouterPssKb` | {'int': 1083} |
| `x11vncPssKb` | {'int': 1083} |
| `xfcePanelPssKb` | {'int': 1083} |
| `xfwm4PssKb` | {'int': 1083} |
| `xvfbPssKb` | {'int': 1083} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 223} |
| `kind` | {'str': 223} |
| `source` | {'str': 223} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1083 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
