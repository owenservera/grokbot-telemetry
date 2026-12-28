# sandbox_telemetry_parse — 2026-12-28 16:27:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=144660 lines=211
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 93 |
| `process_role_sample` | 93 |
| `store_fuse_start` | 17 |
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
| `chromeBrowserPssKb` | {'int': 93} |
| `chromeGpuPssKb` | {'int': 93} |
| `chromeOtherPssKb` | {'int': 93} |
| `chromeProcesses` | {'int': 93} |
| `chromeProfiles` | {'int': 93} |
| `chromeRendererMaxPssKb` | {'int': 93} |
| `chromeRendererPssKb` | {'int': 93} |
| `chromeRenderers` | {'int': 93} |
| `chromeTabs` | {'int': 93} |
| `chromeTabsProbedProfiles` | {'int': 93} |
| `chromeUtilityPssKb` | {'int': 93} |
| `desktopPssKb` | {'int': 93} |
| `hostPssKb` | {'int': 93} |
| `initMode` | {'str': 93} |
| `kind` | {'str': 93} |
| `memAvailableKb` | {'int': 93} |
| `memTotalKb` | {'int': 93} |
| `memoryTuning` | {'bool': 93} |
| `otherPssKb` | {'int': 93} |
| `processes` | {'int': 93} |
| `pssFallbackProcesses` | {'int': 93} |
| `pssShmemKb` | {'int': 93} |
| `shmemKb` | {'int': 93} |
| `systemdProcesses` | {'int': 93} |
| `systemdPssKb` | {'int': 93} |
| `tmpfsDevShmKb` | {'int': 93} |
| `tmpfsOtherKb` | {'int': 93} |
| `tmpfsRunKb` | {'int': 93} |
| `tmpfsRunUserKb` | {'int': 93} |
| `tmpfsTailnetKb` | {'int': 93} |
| `tmpfsTotalUsedKb` | {'int': 93} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 93} |
| `boundedLogPssKb` | {'int': 93} |
| `boxNodeOtherPssKb` | {'int': 93} |
| `boxSystemPssKb` | {'int': 93} |
| `cookiePersistPssKb` | {'int': 93} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 93} |
| `desktopOtherPssKb` | {'int': 93} |
| `egressTunnelPssKb` | {'int': 93} |
| `execDaemonPrimaryPssKb` | {'int': 93} |
| `execDaemonWindowProcesses` | {'int': 93} |
| `execDaemonWindowPssKb` | {'int': 93} |
| `exitWatchPssKb` | {'int': 93} |
| `kind` | {'str': 93} |
| `memoryTuning` | {'bool': 93} |
| `memoryWatchPssKb` | {'int': 93} |
| `picomPssKb` | {'int': 93} |
| `playwrightServerPssKb` | {'int': 93} |
| `playwrightWorkerPssKb` | {'int': 93} |
| `sandHostPssKb` | {'int': 93} |
| `sessionSyncPssKb` | {'int': 93} |
| `storeFusePssKb` | {'int': 93} |
| `supervisorPssKb` | {'int': 93} |
| `systemdJournaldPssKb` | {'int': 93} |
| `systemdOtherPssKb` | {'int': 93} |
| `trustAnchorsPssKb` | {'int': 93} |
| `uaGovernorPssKb` | {'int': 93} |
| `unrecognizedNodeProcesses` | {'int': 93} |
| `unrecognizedNodePssKb` | {'int': 93} |
| `unrecognizedOtherPssKb` | {'int': 93} |
| `webBotAuthPssKb` | {'int': 93} |
| `websockifyPssKb` | {'int': 93} |
| `windowRouterPssKb` | {'int': 93} |
| `x11vncPssKb` | {'int': 93} |
| `xfcePanelPssKb` | {'int': 93} |
| `xfwm4PssKb` | {'int': 93} |
| `xvfbPssKb` | {'int': 93} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 17} |
| `kind` | {'str': 17} |
| `source` | {'str': 17} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=93 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
