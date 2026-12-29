# sandbox_telemetry_parse — 2026-12-29 13:10:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1534435 lines=2187
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 990 |
| `process_role_sample` | 990 |
| `store_fuse_start` | 199 |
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
| `chromeBrowserPssKb` | {'int': 990} |
| `chromeGpuPssKb` | {'int': 990} |
| `chromeOtherPssKb` | {'int': 990} |
| `chromeProcesses` | {'int': 990} |
| `chromeProfiles` | {'int': 990} |
| `chromeRendererMaxPssKb` | {'int': 990} |
| `chromeRendererPssKb` | {'int': 990} |
| `chromeRenderers` | {'int': 990} |
| `chromeTabs` | {'int': 990} |
| `chromeTabsProbedProfiles` | {'int': 990} |
| `chromeUtilityPssKb` | {'int': 990} |
| `desktopPssKb` | {'int': 990} |
| `hostPssKb` | {'int': 990} |
| `initMode` | {'str': 990} |
| `kind` | {'str': 990} |
| `memAvailableKb` | {'int': 990} |
| `memTotalKb` | {'int': 990} |
| `memoryTuning` | {'bool': 990} |
| `otherPssKb` | {'int': 990} |
| `processes` | {'int': 990} |
| `pssFallbackProcesses` | {'int': 990} |
| `pssShmemKb` | {'int': 990} |
| `shmemKb` | {'int': 990} |
| `systemdProcesses` | {'int': 990} |
| `systemdPssKb` | {'int': 990} |
| `tmpfsDevShmKb` | {'int': 990} |
| `tmpfsOtherKb` | {'int': 990} |
| `tmpfsRunKb` | {'int': 990} |
| `tmpfsRunUserKb` | {'int': 990} |
| `tmpfsTailnetKb` | {'int': 990} |
| `tmpfsTotalUsedKb` | {'int': 990} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 990} |
| `boundedLogPssKb` | {'int': 990} |
| `boxNodeOtherPssKb` | {'int': 990} |
| `boxSystemPssKb` | {'int': 990} |
| `cookiePersistPssKb` | {'int': 990} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 990} |
| `desktopOtherPssKb` | {'int': 990} |
| `egressTunnelPssKb` | {'int': 990} |
| `execDaemonPrimaryPssKb` | {'int': 990} |
| `execDaemonWindowProcesses` | {'int': 990} |
| `execDaemonWindowPssKb` | {'int': 990} |
| `exitWatchPssKb` | {'int': 990} |
| `kind` | {'str': 990} |
| `memoryTuning` | {'bool': 990} |
| `memoryWatchPssKb` | {'int': 990} |
| `picomPssKb` | {'int': 990} |
| `playwrightServerPssKb` | {'int': 990} |
| `playwrightWorkerPssKb` | {'int': 990} |
| `sandHostPssKb` | {'int': 990} |
| `sessionSyncPssKb` | {'int': 990} |
| `storeFusePssKb` | {'int': 990} |
| `supervisorPssKb` | {'int': 990} |
| `systemdJournaldPssKb` | {'int': 990} |
| `systemdOtherPssKb` | {'int': 990} |
| `trustAnchorsPssKb` | {'int': 990} |
| `uaGovernorPssKb` | {'int': 990} |
| `unrecognizedNodeProcesses` | {'int': 990} |
| `unrecognizedNodePssKb` | {'int': 990} |
| `unrecognizedOtherPssKb` | {'int': 990} |
| `webBotAuthPssKb` | {'int': 990} |
| `websockifyPssKb` | {'int': 990} |
| `windowRouterPssKb` | {'int': 990} |
| `x11vncPssKb` | {'int': 990} |
| `xfcePanelPssKb` | {'int': 990} |
| `xfwm4PssKb` | {'int': 990} |
| `xvfbPssKb` | {'int': 990} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 199} |
| `kind` | {'str': 199} |
| `source` | {'str': 199} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=990 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
