# sandbox_telemetry_parse — 2026-12-29 12:24:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1483330 lines=2114
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 957 |
| `process_role_sample` | 957 |
| `store_fuse_start` | 192 |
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
| `chromeBrowserPssKb` | {'int': 957} |
| `chromeGpuPssKb` | {'int': 957} |
| `chromeOtherPssKb` | {'int': 957} |
| `chromeProcesses` | {'int': 957} |
| `chromeProfiles` | {'int': 957} |
| `chromeRendererMaxPssKb` | {'int': 957} |
| `chromeRendererPssKb` | {'int': 957} |
| `chromeRenderers` | {'int': 957} |
| `chromeTabs` | {'int': 957} |
| `chromeTabsProbedProfiles` | {'int': 957} |
| `chromeUtilityPssKb` | {'int': 957} |
| `desktopPssKb` | {'int': 957} |
| `hostPssKb` | {'int': 957} |
| `initMode` | {'str': 957} |
| `kind` | {'str': 957} |
| `memAvailableKb` | {'int': 957} |
| `memTotalKb` | {'int': 957} |
| `memoryTuning` | {'bool': 957} |
| `otherPssKb` | {'int': 957} |
| `processes` | {'int': 957} |
| `pssFallbackProcesses` | {'int': 957} |
| `pssShmemKb` | {'int': 957} |
| `shmemKb` | {'int': 957} |
| `systemdProcesses` | {'int': 957} |
| `systemdPssKb` | {'int': 957} |
| `tmpfsDevShmKb` | {'int': 957} |
| `tmpfsOtherKb` | {'int': 957} |
| `tmpfsRunKb` | {'int': 957} |
| `tmpfsRunUserKb` | {'int': 957} |
| `tmpfsTailnetKb` | {'int': 957} |
| `tmpfsTotalUsedKb` | {'int': 957} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 957} |
| `boundedLogPssKb` | {'int': 957} |
| `boxNodeOtherPssKb` | {'int': 957} |
| `boxSystemPssKb` | {'int': 957} |
| `cookiePersistPssKb` | {'int': 957} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 957} |
| `desktopOtherPssKb` | {'int': 957} |
| `egressTunnelPssKb` | {'int': 957} |
| `execDaemonPrimaryPssKb` | {'int': 957} |
| `execDaemonWindowProcesses` | {'int': 957} |
| `execDaemonWindowPssKb` | {'int': 957} |
| `exitWatchPssKb` | {'int': 957} |
| `kind` | {'str': 957} |
| `memoryTuning` | {'bool': 957} |
| `memoryWatchPssKb` | {'int': 957} |
| `picomPssKb` | {'int': 957} |
| `playwrightServerPssKb` | {'int': 957} |
| `playwrightWorkerPssKb` | {'int': 957} |
| `sandHostPssKb` | {'int': 957} |
| `sessionSyncPssKb` | {'int': 957} |
| `storeFusePssKb` | {'int': 957} |
| `supervisorPssKb` | {'int': 957} |
| `systemdJournaldPssKb` | {'int': 957} |
| `systemdOtherPssKb` | {'int': 957} |
| `trustAnchorsPssKb` | {'int': 957} |
| `uaGovernorPssKb` | {'int': 957} |
| `unrecognizedNodeProcesses` | {'int': 957} |
| `unrecognizedNodePssKb` | {'int': 957} |
| `unrecognizedOtherPssKb` | {'int': 957} |
| `webBotAuthPssKb` | {'int': 957} |
| `websockifyPssKb` | {'int': 957} |
| `windowRouterPssKb` | {'int': 957} |
| `x11vncPssKb` | {'int': 957} |
| `xfcePanelPssKb` | {'int': 957} |
| `xfwm4PssKb` | {'int': 957} |
| `xvfbPssKb` | {'int': 957} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 192} |
| `kind` | {'str': 192} |
| `source` | {'str': 192} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=957 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
