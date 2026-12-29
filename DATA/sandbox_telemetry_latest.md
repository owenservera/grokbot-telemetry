# sandbox_telemetry_parse — 2026-12-29 08:20:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1209388 lines=1727
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 780 |
| `process_role_sample` | 780 |
| `store_fuse_start` | 159 |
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
| `chromeBrowserPssKb` | {'int': 780} |
| `chromeGpuPssKb` | {'int': 780} |
| `chromeOtherPssKb` | {'int': 780} |
| `chromeProcesses` | {'int': 780} |
| `chromeProfiles` | {'int': 780} |
| `chromeRendererMaxPssKb` | {'int': 780} |
| `chromeRendererPssKb` | {'int': 780} |
| `chromeRenderers` | {'int': 780} |
| `chromeTabs` | {'int': 780} |
| `chromeTabsProbedProfiles` | {'int': 780} |
| `chromeUtilityPssKb` | {'int': 780} |
| `desktopPssKb` | {'int': 780} |
| `hostPssKb` | {'int': 780} |
| `initMode` | {'str': 780} |
| `kind` | {'str': 780} |
| `memAvailableKb` | {'int': 780} |
| `memTotalKb` | {'int': 780} |
| `memoryTuning` | {'bool': 780} |
| `otherPssKb` | {'int': 780} |
| `processes` | {'int': 780} |
| `pssFallbackProcesses` | {'int': 780} |
| `pssShmemKb` | {'int': 780} |
| `shmemKb` | {'int': 780} |
| `systemdProcesses` | {'int': 780} |
| `systemdPssKb` | {'int': 780} |
| `tmpfsDevShmKb` | {'int': 780} |
| `tmpfsOtherKb` | {'int': 780} |
| `tmpfsRunKb` | {'int': 780} |
| `tmpfsRunUserKb` | {'int': 780} |
| `tmpfsTailnetKb` | {'int': 780} |
| `tmpfsTotalUsedKb` | {'int': 780} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 780} |
| `boundedLogPssKb` | {'int': 780} |
| `boxNodeOtherPssKb` | {'int': 780} |
| `boxSystemPssKb` | {'int': 780} |
| `cookiePersistPssKb` | {'int': 780} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 780} |
| `desktopOtherPssKb` | {'int': 780} |
| `egressTunnelPssKb` | {'int': 780} |
| `execDaemonPrimaryPssKb` | {'int': 780} |
| `execDaemonWindowProcesses` | {'int': 780} |
| `execDaemonWindowPssKb` | {'int': 780} |
| `exitWatchPssKb` | {'int': 780} |
| `kind` | {'str': 780} |
| `memoryTuning` | {'bool': 780} |
| `memoryWatchPssKb` | {'int': 780} |
| `picomPssKb` | {'int': 780} |
| `playwrightServerPssKb` | {'int': 780} |
| `playwrightWorkerPssKb` | {'int': 780} |
| `sandHostPssKb` | {'int': 780} |
| `sessionSyncPssKb` | {'int': 780} |
| `storeFusePssKb` | {'int': 780} |
| `supervisorPssKb` | {'int': 780} |
| `systemdJournaldPssKb` | {'int': 780} |
| `systemdOtherPssKb` | {'int': 780} |
| `trustAnchorsPssKb` | {'int': 780} |
| `uaGovernorPssKb` | {'int': 780} |
| `unrecognizedNodeProcesses` | {'int': 780} |
| `unrecognizedNodePssKb` | {'int': 780} |
| `unrecognizedOtherPssKb` | {'int': 780} |
| `webBotAuthPssKb` | {'int': 780} |
| `websockifyPssKb` | {'int': 780} |
| `windowRouterPssKb` | {'int': 780} |
| `x11vncPssKb` | {'int': 780} |
| `xfcePanelPssKb` | {'int': 780} |
| `xfwm4PssKb` | {'int': 780} |
| `xvfbPssKb` | {'int': 780} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 159} |
| `kind` | {'str': 159} |
| `source` | {'str': 159} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=780 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
