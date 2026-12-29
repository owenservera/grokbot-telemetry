# sandbox_telemetry_parse — 2026-12-29 15:54:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1698938 lines=2426
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1096 |
| `process_role_sample` | 1096 |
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
| `chromeBrowserPssKb` | {'int': 1096} |
| `chromeGpuPssKb` | {'int': 1096} |
| `chromeOtherPssKb` | {'int': 1096} |
| `chromeProcesses` | {'int': 1096} |
| `chromeProfiles` | {'int': 1096} |
| `chromeRendererMaxPssKb` | {'int': 1096} |
| `chromeRendererPssKb` | {'int': 1096} |
| `chromeRenderers` | {'int': 1096} |
| `chromeTabs` | {'int': 1096} |
| `chromeTabsProbedProfiles` | {'int': 1096} |
| `chromeUtilityPssKb` | {'int': 1096} |
| `desktopPssKb` | {'int': 1096} |
| `hostPssKb` | {'int': 1096} |
| `initMode` | {'str': 1096} |
| `kind` | {'str': 1096} |
| `memAvailableKb` | {'int': 1096} |
| `memTotalKb` | {'int': 1096} |
| `memoryTuning` | {'bool': 1096} |
| `otherPssKb` | {'int': 1096} |
| `processes` | {'int': 1096} |
| `pssFallbackProcesses` | {'int': 1096} |
| `pssShmemKb` | {'int': 1096} |
| `shmemKb` | {'int': 1096} |
| `systemdProcesses` | {'int': 1096} |
| `systemdPssKb` | {'int': 1096} |
| `tmpfsDevShmKb` | {'int': 1096} |
| `tmpfsOtherKb` | {'int': 1096} |
| `tmpfsRunKb` | {'int': 1096} |
| `tmpfsRunUserKb` | {'int': 1096} |
| `tmpfsTailnetKb` | {'int': 1096} |
| `tmpfsTotalUsedKb` | {'int': 1096} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1096} |
| `boundedLogPssKb` | {'int': 1096} |
| `boxNodeOtherPssKb` | {'int': 1096} |
| `boxSystemPssKb` | {'int': 1096} |
| `cookiePersistPssKb` | {'int': 1096} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1096} |
| `desktopOtherPssKb` | {'int': 1096} |
| `egressTunnelPssKb` | {'int': 1096} |
| `execDaemonPrimaryPssKb` | {'int': 1096} |
| `execDaemonWindowProcesses` | {'int': 1096} |
| `execDaemonWindowPssKb` | {'int': 1096} |
| `exitWatchPssKb` | {'int': 1096} |
| `kind` | {'str': 1096} |
| `memoryTuning` | {'bool': 1096} |
| `memoryWatchPssKb` | {'int': 1096} |
| `picomPssKb` | {'int': 1096} |
| `playwrightServerPssKb` | {'int': 1096} |
| `playwrightWorkerPssKb` | {'int': 1096} |
| `sandHostPssKb` | {'int': 1096} |
| `sessionSyncPssKb` | {'int': 1096} |
| `storeFusePssKb` | {'int': 1096} |
| `supervisorPssKb` | {'int': 1096} |
| `systemdJournaldPssKb` | {'int': 1096} |
| `systemdOtherPssKb` | {'int': 1096} |
| `trustAnchorsPssKb` | {'int': 1096} |
| `uaGovernorPssKb` | {'int': 1096} |
| `unrecognizedNodeProcesses` | {'int': 1096} |
| `unrecognizedNodePssKb` | {'int': 1096} |
| `unrecognizedOtherPssKb` | {'int': 1096} |
| `webBotAuthPssKb` | {'int': 1096} |
| `websockifyPssKb` | {'int': 1096} |
| `windowRouterPssKb` | {'int': 1096} |
| `x11vncPssKb` | {'int': 1096} |
| `xfcePanelPssKb` | {'int': 1096} |
| `xfwm4PssKb` | {'int': 1096} |
| `xvfbPssKb` | {'int': 1096} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 226} |
| `kind` | {'str': 226} |
| `source` | {'str': 226} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1096 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
