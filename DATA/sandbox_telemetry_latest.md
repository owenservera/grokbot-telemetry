# sandbox_telemetry_parse — 2026-12-29 07:35:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1172135 lines=1673
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 756 |
| `process_role_sample` | 756 |
| `store_fuse_start` | 153 |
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
| `chromeBrowserPssKb` | {'int': 756} |
| `chromeGpuPssKb` | {'int': 756} |
| `chromeOtherPssKb` | {'int': 756} |
| `chromeProcesses` | {'int': 756} |
| `chromeProfiles` | {'int': 756} |
| `chromeRendererMaxPssKb` | {'int': 756} |
| `chromeRendererPssKb` | {'int': 756} |
| `chromeRenderers` | {'int': 756} |
| `chromeTabs` | {'int': 756} |
| `chromeTabsProbedProfiles` | {'int': 756} |
| `chromeUtilityPssKb` | {'int': 756} |
| `desktopPssKb` | {'int': 756} |
| `hostPssKb` | {'int': 756} |
| `initMode` | {'str': 756} |
| `kind` | {'str': 756} |
| `memAvailableKb` | {'int': 756} |
| `memTotalKb` | {'int': 756} |
| `memoryTuning` | {'bool': 756} |
| `otherPssKb` | {'int': 756} |
| `processes` | {'int': 756} |
| `pssFallbackProcesses` | {'int': 756} |
| `pssShmemKb` | {'int': 756} |
| `shmemKb` | {'int': 756} |
| `systemdProcesses` | {'int': 756} |
| `systemdPssKb` | {'int': 756} |
| `tmpfsDevShmKb` | {'int': 756} |
| `tmpfsOtherKb` | {'int': 756} |
| `tmpfsRunKb` | {'int': 756} |
| `tmpfsRunUserKb` | {'int': 756} |
| `tmpfsTailnetKb` | {'int': 756} |
| `tmpfsTotalUsedKb` | {'int': 756} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 756} |
| `boundedLogPssKb` | {'int': 756} |
| `boxNodeOtherPssKb` | {'int': 756} |
| `boxSystemPssKb` | {'int': 756} |
| `cookiePersistPssKb` | {'int': 756} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 756} |
| `desktopOtherPssKb` | {'int': 756} |
| `egressTunnelPssKb` | {'int': 756} |
| `execDaemonPrimaryPssKb` | {'int': 756} |
| `execDaemonWindowProcesses` | {'int': 756} |
| `execDaemonWindowPssKb` | {'int': 756} |
| `exitWatchPssKb` | {'int': 756} |
| `kind` | {'str': 756} |
| `memoryTuning` | {'bool': 756} |
| `memoryWatchPssKb` | {'int': 756} |
| `picomPssKb` | {'int': 756} |
| `playwrightServerPssKb` | {'int': 756} |
| `playwrightWorkerPssKb` | {'int': 756} |
| `sandHostPssKb` | {'int': 756} |
| `sessionSyncPssKb` | {'int': 756} |
| `storeFusePssKb` | {'int': 756} |
| `supervisorPssKb` | {'int': 756} |
| `systemdJournaldPssKb` | {'int': 756} |
| `systemdOtherPssKb` | {'int': 756} |
| `trustAnchorsPssKb` | {'int': 756} |
| `uaGovernorPssKb` | {'int': 756} |
| `unrecognizedNodeProcesses` | {'int': 756} |
| `unrecognizedNodePssKb` | {'int': 756} |
| `unrecognizedOtherPssKb` | {'int': 756} |
| `webBotAuthPssKb` | {'int': 756} |
| `websockifyPssKb` | {'int': 756} |
| `windowRouterPssKb` | {'int': 756} |
| `x11vncPssKb` | {'int': 756} |
| `xfcePanelPssKb` | {'int': 756} |
| `xfwm4PssKb` | {'int': 756} |
| `xvfbPssKb` | {'int': 756} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 153} |
| `kind` | {'str': 153} |
| `source` | {'str': 153} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=756 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
