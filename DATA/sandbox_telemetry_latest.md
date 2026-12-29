# sandbox_telemetry_parse — 2026-12-29 15:47:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1688207 lines=2412
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1089 |
| `process_role_sample` | 1089 |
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
| `chromeBrowserPssKb` | {'int': 1089} |
| `chromeGpuPssKb` | {'int': 1089} |
| `chromeOtherPssKb` | {'int': 1089} |
| `chromeProcesses` | {'int': 1089} |
| `chromeProfiles` | {'int': 1089} |
| `chromeRendererMaxPssKb` | {'int': 1089} |
| `chromeRendererPssKb` | {'int': 1089} |
| `chromeRenderers` | {'int': 1089} |
| `chromeTabs` | {'int': 1089} |
| `chromeTabsProbedProfiles` | {'int': 1089} |
| `chromeUtilityPssKb` | {'int': 1089} |
| `desktopPssKb` | {'int': 1089} |
| `hostPssKb` | {'int': 1089} |
| `initMode` | {'str': 1089} |
| `kind` | {'str': 1089} |
| `memAvailableKb` | {'int': 1089} |
| `memTotalKb` | {'int': 1089} |
| `memoryTuning` | {'bool': 1089} |
| `otherPssKb` | {'int': 1089} |
| `processes` | {'int': 1089} |
| `pssFallbackProcesses` | {'int': 1089} |
| `pssShmemKb` | {'int': 1089} |
| `shmemKb` | {'int': 1089} |
| `systemdProcesses` | {'int': 1089} |
| `systemdPssKb` | {'int': 1089} |
| `tmpfsDevShmKb` | {'int': 1089} |
| `tmpfsOtherKb` | {'int': 1089} |
| `tmpfsRunKb` | {'int': 1089} |
| `tmpfsRunUserKb` | {'int': 1089} |
| `tmpfsTailnetKb` | {'int': 1089} |
| `tmpfsTotalUsedKb` | {'int': 1089} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1089} |
| `boundedLogPssKb` | {'int': 1089} |
| `boxNodeOtherPssKb` | {'int': 1089} |
| `boxSystemPssKb` | {'int': 1089} |
| `cookiePersistPssKb` | {'int': 1089} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1089} |
| `desktopOtherPssKb` | {'int': 1089} |
| `egressTunnelPssKb` | {'int': 1089} |
| `execDaemonPrimaryPssKb` | {'int': 1089} |
| `execDaemonWindowProcesses` | {'int': 1089} |
| `execDaemonWindowPssKb` | {'int': 1089} |
| `exitWatchPssKb` | {'int': 1089} |
| `kind` | {'str': 1089} |
| `memoryTuning` | {'bool': 1089} |
| `memoryWatchPssKb` | {'int': 1089} |
| `picomPssKb` | {'int': 1089} |
| `playwrightServerPssKb` | {'int': 1089} |
| `playwrightWorkerPssKb` | {'int': 1089} |
| `sandHostPssKb` | {'int': 1089} |
| `sessionSyncPssKb` | {'int': 1089} |
| `storeFusePssKb` | {'int': 1089} |
| `supervisorPssKb` | {'int': 1089} |
| `systemdJournaldPssKb` | {'int': 1089} |
| `systemdOtherPssKb` | {'int': 1089} |
| `trustAnchorsPssKb` | {'int': 1089} |
| `uaGovernorPssKb` | {'int': 1089} |
| `unrecognizedNodeProcesses` | {'int': 1089} |
| `unrecognizedNodePssKb` | {'int': 1089} |
| `unrecognizedOtherPssKb` | {'int': 1089} |
| `webBotAuthPssKb` | {'int': 1089} |
| `websockifyPssKb` | {'int': 1089} |
| `windowRouterPssKb` | {'int': 1089} |
| `x11vncPssKb` | {'int': 1089} |
| `xfcePanelPssKb` | {'int': 1089} |
| `xfwm4PssKb` | {'int': 1089} |
| `xvfbPssKb` | {'int': 1089} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 226} |
| `kind` | {'str': 226} |
| `source` | {'str': 226} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1089 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
