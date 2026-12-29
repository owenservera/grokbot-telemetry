# sandbox_telemetry_parse — 2026-12-29 14:25:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1605922 lines=2292
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1036 |
| `process_role_sample` | 1036 |
| `store_fuse_start` | 212 |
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
| `chromeBrowserPssKb` | {'int': 1036} |
| `chromeGpuPssKb` | {'int': 1036} |
| `chromeOtherPssKb` | {'int': 1036} |
| `chromeProcesses` | {'int': 1036} |
| `chromeProfiles` | {'int': 1036} |
| `chromeRendererMaxPssKb` | {'int': 1036} |
| `chromeRendererPssKb` | {'int': 1036} |
| `chromeRenderers` | {'int': 1036} |
| `chromeTabs` | {'int': 1036} |
| `chromeTabsProbedProfiles` | {'int': 1036} |
| `chromeUtilityPssKb` | {'int': 1036} |
| `desktopPssKb` | {'int': 1036} |
| `hostPssKb` | {'int': 1036} |
| `initMode` | {'str': 1036} |
| `kind` | {'str': 1036} |
| `memAvailableKb` | {'int': 1036} |
| `memTotalKb` | {'int': 1036} |
| `memoryTuning` | {'bool': 1036} |
| `otherPssKb` | {'int': 1036} |
| `processes` | {'int': 1036} |
| `pssFallbackProcesses` | {'int': 1036} |
| `pssShmemKb` | {'int': 1036} |
| `shmemKb` | {'int': 1036} |
| `systemdProcesses` | {'int': 1036} |
| `systemdPssKb` | {'int': 1036} |
| `tmpfsDevShmKb` | {'int': 1036} |
| `tmpfsOtherKb` | {'int': 1036} |
| `tmpfsRunKb` | {'int': 1036} |
| `tmpfsRunUserKb` | {'int': 1036} |
| `tmpfsTailnetKb` | {'int': 1036} |
| `tmpfsTotalUsedKb` | {'int': 1036} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1036} |
| `boundedLogPssKb` | {'int': 1036} |
| `boxNodeOtherPssKb` | {'int': 1036} |
| `boxSystemPssKb` | {'int': 1036} |
| `cookiePersistPssKb` | {'int': 1036} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1036} |
| `desktopOtherPssKb` | {'int': 1036} |
| `egressTunnelPssKb` | {'int': 1036} |
| `execDaemonPrimaryPssKb` | {'int': 1036} |
| `execDaemonWindowProcesses` | {'int': 1036} |
| `execDaemonWindowPssKb` | {'int': 1036} |
| `exitWatchPssKb` | {'int': 1036} |
| `kind` | {'str': 1036} |
| `memoryTuning` | {'bool': 1036} |
| `memoryWatchPssKb` | {'int': 1036} |
| `picomPssKb` | {'int': 1036} |
| `playwrightServerPssKb` | {'int': 1036} |
| `playwrightWorkerPssKb` | {'int': 1036} |
| `sandHostPssKb` | {'int': 1036} |
| `sessionSyncPssKb` | {'int': 1036} |
| `storeFusePssKb` | {'int': 1036} |
| `supervisorPssKb` | {'int': 1036} |
| `systemdJournaldPssKb` | {'int': 1036} |
| `systemdOtherPssKb` | {'int': 1036} |
| `trustAnchorsPssKb` | {'int': 1036} |
| `uaGovernorPssKb` | {'int': 1036} |
| `unrecognizedNodeProcesses` | {'int': 1036} |
| `unrecognizedNodePssKb` | {'int': 1036} |
| `unrecognizedOtherPssKb` | {'int': 1036} |
| `webBotAuthPssKb` | {'int': 1036} |
| `websockifyPssKb` | {'int': 1036} |
| `windowRouterPssKb` | {'int': 1036} |
| `x11vncPssKb` | {'int': 1036} |
| `xfcePanelPssKb` | {'int': 1036} |
| `xfwm4PssKb` | {'int': 1036} |
| `xvfbPssKb` | {'int': 1036} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 212} |
| `kind` | {'str': 212} |
| `source` | {'str': 212} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1036 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
