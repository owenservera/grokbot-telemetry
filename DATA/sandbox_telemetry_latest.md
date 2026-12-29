# sandbox_telemetry_parse — 2026-12-29 01:47:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=783174 lines=1119
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 505 |
| `process_role_sample` | 505 |
| `store_fuse_start` | 101 |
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
| `chromeBrowserPssKb` | {'int': 505} |
| `chromeGpuPssKb` | {'int': 505} |
| `chromeOtherPssKb` | {'int': 505} |
| `chromeProcesses` | {'int': 505} |
| `chromeProfiles` | {'int': 505} |
| `chromeRendererMaxPssKb` | {'int': 505} |
| `chromeRendererPssKb` | {'int': 505} |
| `chromeRenderers` | {'int': 505} |
| `chromeTabs` | {'int': 505} |
| `chromeTabsProbedProfiles` | {'int': 505} |
| `chromeUtilityPssKb` | {'int': 505} |
| `desktopPssKb` | {'int': 505} |
| `hostPssKb` | {'int': 505} |
| `initMode` | {'str': 505} |
| `kind` | {'str': 505} |
| `memAvailableKb` | {'int': 505} |
| `memTotalKb` | {'int': 505} |
| `memoryTuning` | {'bool': 505} |
| `otherPssKb` | {'int': 505} |
| `processes` | {'int': 505} |
| `pssFallbackProcesses` | {'int': 505} |
| `pssShmemKb` | {'int': 505} |
| `shmemKb` | {'int': 505} |
| `systemdProcesses` | {'int': 505} |
| `systemdPssKb` | {'int': 505} |
| `tmpfsDevShmKb` | {'int': 505} |
| `tmpfsOtherKb` | {'int': 505} |
| `tmpfsRunKb` | {'int': 505} |
| `tmpfsRunUserKb` | {'int': 505} |
| `tmpfsTailnetKb` | {'int': 505} |
| `tmpfsTotalUsedKb` | {'int': 505} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 505} |
| `boundedLogPssKb` | {'int': 505} |
| `boxNodeOtherPssKb` | {'int': 505} |
| `boxSystemPssKb` | {'int': 505} |
| `cookiePersistPssKb` | {'int': 505} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 505} |
| `desktopOtherPssKb` | {'int': 505} |
| `egressTunnelPssKb` | {'int': 505} |
| `execDaemonPrimaryPssKb` | {'int': 505} |
| `execDaemonWindowProcesses` | {'int': 505} |
| `execDaemonWindowPssKb` | {'int': 505} |
| `exitWatchPssKb` | {'int': 505} |
| `kind` | {'str': 505} |
| `memoryTuning` | {'bool': 505} |
| `memoryWatchPssKb` | {'int': 505} |
| `picomPssKb` | {'int': 505} |
| `playwrightServerPssKb` | {'int': 505} |
| `playwrightWorkerPssKb` | {'int': 505} |
| `sandHostPssKb` | {'int': 505} |
| `sessionSyncPssKb` | {'int': 505} |
| `storeFusePssKb` | {'int': 505} |
| `supervisorPssKb` | {'int': 505} |
| `systemdJournaldPssKb` | {'int': 505} |
| `systemdOtherPssKb` | {'int': 505} |
| `trustAnchorsPssKb` | {'int': 505} |
| `uaGovernorPssKb` | {'int': 505} |
| `unrecognizedNodeProcesses` | {'int': 505} |
| `unrecognizedNodePssKb` | {'int': 505} |
| `unrecognizedOtherPssKb` | {'int': 505} |
| `webBotAuthPssKb` | {'int': 505} |
| `websockifyPssKb` | {'int': 505} |
| `windowRouterPssKb` | {'int': 505} |
| `x11vncPssKb` | {'int': 505} |
| `xfcePanelPssKb` | {'int': 505} |
| `xfwm4PssKb` | {'int': 505} |
| `xvfbPssKb` | {'int': 505} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 101} |
| `kind` | {'str': 101} |
| `source` | {'str': 101} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=505 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
