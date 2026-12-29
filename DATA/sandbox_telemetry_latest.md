# sandbox_telemetry_parse — 2026-12-29 16:00:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1706603 lines=2436
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1101 |
| `process_role_sample` | 1101 |
| `store_fuse_start` | 226 |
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
| `chromeBrowserPssKb` | {'int': 1101} |
| `chromeGpuPssKb` | {'int': 1101} |
| `chromeOtherPssKb` | {'int': 1101} |
| `chromeProcesses` | {'int': 1101} |
| `chromeProfiles` | {'int': 1101} |
| `chromeRendererMaxPssKb` | {'int': 1101} |
| `chromeRendererPssKb` | {'int': 1101} |
| `chromeRenderers` | {'int': 1101} |
| `chromeTabs` | {'int': 1101} |
| `chromeTabsProbedProfiles` | {'int': 1101} |
| `chromeUtilityPssKb` | {'int': 1101} |
| `desktopPssKb` | {'int': 1101} |
| `hostPssKb` | {'int': 1101} |
| `initMode` | {'str': 1101} |
| `kind` | {'str': 1101} |
| `memAvailableKb` | {'int': 1101} |
| `memTotalKb` | {'int': 1101} |
| `memoryTuning` | {'bool': 1101} |
| `otherPssKb` | {'int': 1101} |
| `processes` | {'int': 1101} |
| `pssFallbackProcesses` | {'int': 1101} |
| `pssShmemKb` | {'int': 1101} |
| `shmemKb` | {'int': 1101} |
| `systemdProcesses` | {'int': 1101} |
| `systemdPssKb` | {'int': 1101} |
| `tmpfsDevShmKb` | {'int': 1101} |
| `tmpfsOtherKb` | {'int': 1101} |
| `tmpfsRunKb` | {'int': 1101} |
| `tmpfsRunUserKb` | {'int': 1101} |
| `tmpfsTailnetKb` | {'int': 1101} |
| `tmpfsTotalUsedKb` | {'int': 1101} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1101} |
| `boundedLogPssKb` | {'int': 1101} |
| `boxNodeOtherPssKb` | {'int': 1101} |
| `boxSystemPssKb` | {'int': 1101} |
| `cookiePersistPssKb` | {'int': 1101} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1101} |
| `desktopOtherPssKb` | {'int': 1101} |
| `egressTunnelPssKb` | {'int': 1101} |
| `execDaemonPrimaryPssKb` | {'int': 1101} |
| `execDaemonWindowProcesses` | {'int': 1101} |
| `execDaemonWindowPssKb` | {'int': 1101} |
| `exitWatchPssKb` | {'int': 1101} |
| `kind` | {'str': 1101} |
| `memoryTuning` | {'bool': 1101} |
| `memoryWatchPssKb` | {'int': 1101} |
| `picomPssKb` | {'int': 1101} |
| `playwrightServerPssKb` | {'int': 1101} |
| `playwrightWorkerPssKb` | {'int': 1101} |
| `sandHostPssKb` | {'int': 1101} |
| `sessionSyncPssKb` | {'int': 1101} |
| `storeFusePssKb` | {'int': 1101} |
| `supervisorPssKb` | {'int': 1101} |
| `systemdJournaldPssKb` | {'int': 1101} |
| `systemdOtherPssKb` | {'int': 1101} |
| `trustAnchorsPssKb` | {'int': 1101} |
| `uaGovernorPssKb` | {'int': 1101} |
| `unrecognizedNodeProcesses` | {'int': 1101} |
| `unrecognizedNodePssKb` | {'int': 1101} |
| `unrecognizedOtherPssKb` | {'int': 1101} |
| `webBotAuthPssKb` | {'int': 1101} |
| `websockifyPssKb` | {'int': 1101} |
| `windowRouterPssKb` | {'int': 1101} |
| `x11vncPssKb` | {'int': 1101} |
| `xfcePanelPssKb` | {'int': 1101} |
| `xfwm4PssKb` | {'int': 1101} |
| `xvfbPssKb` | {'int': 1101} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 226} |
| `kind` | {'str': 226} |
| `source` | {'str': 226} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1101 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
