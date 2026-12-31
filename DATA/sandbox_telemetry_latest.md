# sandbox_telemetry_parse — 2026-12-31 13:16:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4704694 lines=6696
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3036 |
| `process_role_sample` | 3036 |
| `store_fuse_start` | 612 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 3036} |
| `chromeGpuPssKb` | {'int': 3036} |
| `chromeOtherPssKb` | {'int': 3036} |
| `chromeProcesses` | {'int': 3036} |
| `chromeProfiles` | {'int': 3036} |
| `chromeRendererMaxPssKb` | {'int': 3036} |
| `chromeRendererPssKb` | {'int': 3036} |
| `chromeRenderers` | {'int': 3036} |
| `chromeTabs` | {'int': 3036} |
| `chromeTabsProbedProfiles` | {'int': 3036} |
| `chromeUtilityPssKb` | {'int': 3036} |
| `desktopPssKb` | {'int': 3036} |
| `hostPssKb` | {'int': 3036} |
| `initMode` | {'str': 3036} |
| `kind` | {'str': 3036} |
| `memAvailableKb` | {'int': 3036} |
| `memTotalKb` | {'int': 3036} |
| `memoryTuning` | {'bool': 3036} |
| `otherPssKb` | {'int': 3036} |
| `processes` | {'int': 3036} |
| `pssFallbackProcesses` | {'int': 3036} |
| `pssShmemKb` | {'int': 3036} |
| `shmemKb` | {'int': 3036} |
| `systemdProcesses` | {'int': 3036} |
| `systemdPssKb` | {'int': 3036} |
| `tmpfsDevShmKb` | {'int': 3036} |
| `tmpfsOtherKb` | {'int': 3036} |
| `tmpfsRunKb` | {'int': 3036} |
| `tmpfsRunUserKb` | {'int': 3036} |
| `tmpfsTailnetKb` | {'int': 3036} |
| `tmpfsTotalUsedKb` | {'int': 3036} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3036} |
| `boundedLogPssKb` | {'int': 3036} |
| `boxNodeOtherPssKb` | {'int': 3036} |
| `boxSystemPssKb` | {'int': 3036} |
| `cookiePersistPssKb` | {'int': 3036} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3036} |
| `desktopOtherPssKb` | {'int': 3036} |
| `egressTunnelPssKb` | {'int': 3036} |
| `execDaemonPrimaryPssKb` | {'int': 3036} |
| `execDaemonWindowProcesses` | {'int': 3036} |
| `execDaemonWindowPssKb` | {'int': 3036} |
| `exitWatchPssKb` | {'int': 3036} |
| `kind` | {'str': 3036} |
| `memoryTuning` | {'bool': 3036} |
| `memoryWatchPssKb` | {'int': 3036} |
| `picomPssKb` | {'int': 3036} |
| `playwrightServerPssKb` | {'int': 3036} |
| `playwrightWorkerPssKb` | {'int': 3036} |
| `sandHostPssKb` | {'int': 3036} |
| `sessionSyncPssKb` | {'int': 3036} |
| `storeFusePssKb` | {'int': 3036} |
| `supervisorPssKb` | {'int': 3036} |
| `systemdJournaldPssKb` | {'int': 3036} |
| `systemdOtherPssKb` | {'int': 3036} |
| `trustAnchorsPssKb` | {'int': 3036} |
| `uaGovernorPssKb` | {'int': 3036} |
| `unrecognizedNodeProcesses` | {'int': 3036} |
| `unrecognizedNodePssKb` | {'int': 3036} |
| `unrecognizedOtherPssKb` | {'int': 3036} |
| `webBotAuthPssKb` | {'int': 3036} |
| `websockifyPssKb` | {'int': 3036} |
| `windowRouterPssKb` | {'int': 3036} |
| `x11vncPssKb` | {'int': 3036} |
| `xfcePanelPssKb` | {'int': 3036} |
| `xfwm4PssKb` | {'int': 3036} |
| `xvfbPssKb` | {'int': 3036} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 612} |
| `kind` | {'str': 612} |
| `source` | {'str': 612} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3036 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
