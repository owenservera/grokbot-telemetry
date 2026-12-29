# sandbox_telemetry_parse — 2026-12-29 11:21:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1418241 lines=2021
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 915 |
| `process_role_sample` | 915 |
| `store_fuse_start` | 183 |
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
| `chromeBrowserPssKb` | {'int': 915} |
| `chromeGpuPssKb` | {'int': 915} |
| `chromeOtherPssKb` | {'int': 915} |
| `chromeProcesses` | {'int': 915} |
| `chromeProfiles` | {'int': 915} |
| `chromeRendererMaxPssKb` | {'int': 915} |
| `chromeRendererPssKb` | {'int': 915} |
| `chromeRenderers` | {'int': 915} |
| `chromeTabs` | {'int': 915} |
| `chromeTabsProbedProfiles` | {'int': 915} |
| `chromeUtilityPssKb` | {'int': 915} |
| `desktopPssKb` | {'int': 915} |
| `hostPssKb` | {'int': 915} |
| `initMode` | {'str': 915} |
| `kind` | {'str': 915} |
| `memAvailableKb` | {'int': 915} |
| `memTotalKb` | {'int': 915} |
| `memoryTuning` | {'bool': 915} |
| `otherPssKb` | {'int': 915} |
| `processes` | {'int': 915} |
| `pssFallbackProcesses` | {'int': 915} |
| `pssShmemKb` | {'int': 915} |
| `shmemKb` | {'int': 915} |
| `systemdProcesses` | {'int': 915} |
| `systemdPssKb` | {'int': 915} |
| `tmpfsDevShmKb` | {'int': 915} |
| `tmpfsOtherKb` | {'int': 915} |
| `tmpfsRunKb` | {'int': 915} |
| `tmpfsRunUserKb` | {'int': 915} |
| `tmpfsTailnetKb` | {'int': 915} |
| `tmpfsTotalUsedKb` | {'int': 915} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 915} |
| `boundedLogPssKb` | {'int': 915} |
| `boxNodeOtherPssKb` | {'int': 915} |
| `boxSystemPssKb` | {'int': 915} |
| `cookiePersistPssKb` | {'int': 915} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 915} |
| `desktopOtherPssKb` | {'int': 915} |
| `egressTunnelPssKb` | {'int': 915} |
| `execDaemonPrimaryPssKb` | {'int': 915} |
| `execDaemonWindowProcesses` | {'int': 915} |
| `execDaemonWindowPssKb` | {'int': 915} |
| `exitWatchPssKb` | {'int': 915} |
| `kind` | {'str': 915} |
| `memoryTuning` | {'bool': 915} |
| `memoryWatchPssKb` | {'int': 915} |
| `picomPssKb` | {'int': 915} |
| `playwrightServerPssKb` | {'int': 915} |
| `playwrightWorkerPssKb` | {'int': 915} |
| `sandHostPssKb` | {'int': 915} |
| `sessionSyncPssKb` | {'int': 915} |
| `storeFusePssKb` | {'int': 915} |
| `supervisorPssKb` | {'int': 915} |
| `systemdJournaldPssKb` | {'int': 915} |
| `systemdOtherPssKb` | {'int': 915} |
| `trustAnchorsPssKb` | {'int': 915} |
| `uaGovernorPssKb` | {'int': 915} |
| `unrecognizedNodeProcesses` | {'int': 915} |
| `unrecognizedNodePssKb` | {'int': 915} |
| `unrecognizedOtherPssKb` | {'int': 915} |
| `webBotAuthPssKb` | {'int': 915} |
| `websockifyPssKb` | {'int': 915} |
| `windowRouterPssKb` | {'int': 915} |
| `x11vncPssKb` | {'int': 915} |
| `xfcePanelPssKb` | {'int': 915} |
| `xfwm4PssKb` | {'int': 915} |
| `xvfbPssKb` | {'int': 915} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 183} |
| `kind` | {'str': 183} |
| `source` | {'str': 183} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=915 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
