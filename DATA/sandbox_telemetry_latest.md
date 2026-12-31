# sandbox_telemetry_parse — 2026-12-31 15:54:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4878431 lines=6946
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3148 |
| `process_role_sample` | 3148 |
| `store_fuse_start` | 638 |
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
| `chromeBrowserPssKb` | {'int': 3148} |
| `chromeGpuPssKb` | {'int': 3148} |
| `chromeOtherPssKb` | {'int': 3148} |
| `chromeProcesses` | {'int': 3148} |
| `chromeProfiles` | {'int': 3148} |
| `chromeRendererMaxPssKb` | {'int': 3148} |
| `chromeRendererPssKb` | {'int': 3148} |
| `chromeRenderers` | {'int': 3148} |
| `chromeTabs` | {'int': 3148} |
| `chromeTabsProbedProfiles` | {'int': 3148} |
| `chromeUtilityPssKb` | {'int': 3148} |
| `desktopPssKb` | {'int': 3148} |
| `hostPssKb` | {'int': 3148} |
| `initMode` | {'str': 3148} |
| `kind` | {'str': 3148} |
| `memAvailableKb` | {'int': 3148} |
| `memTotalKb` | {'int': 3148} |
| `memoryTuning` | {'bool': 3148} |
| `otherPssKb` | {'int': 3148} |
| `processes` | {'int': 3148} |
| `pssFallbackProcesses` | {'int': 3148} |
| `pssShmemKb` | {'int': 3148} |
| `shmemKb` | {'int': 3148} |
| `systemdProcesses` | {'int': 3148} |
| `systemdPssKb` | {'int': 3148} |
| `tmpfsDevShmKb` | {'int': 3148} |
| `tmpfsOtherKb` | {'int': 3148} |
| `tmpfsRunKb` | {'int': 3148} |
| `tmpfsRunUserKb` | {'int': 3148} |
| `tmpfsTailnetKb` | {'int': 3148} |
| `tmpfsTotalUsedKb` | {'int': 3148} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3148} |
| `boundedLogPssKb` | {'int': 3148} |
| `boxNodeOtherPssKb` | {'int': 3148} |
| `boxSystemPssKb` | {'int': 3148} |
| `cookiePersistPssKb` | {'int': 3148} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3148} |
| `desktopOtherPssKb` | {'int': 3148} |
| `egressTunnelPssKb` | {'int': 3148} |
| `execDaemonPrimaryPssKb` | {'int': 3148} |
| `execDaemonWindowProcesses` | {'int': 3148} |
| `execDaemonWindowPssKb` | {'int': 3148} |
| `exitWatchPssKb` | {'int': 3148} |
| `kind` | {'str': 3148} |
| `memoryTuning` | {'bool': 3148} |
| `memoryWatchPssKb` | {'int': 3148} |
| `picomPssKb` | {'int': 3148} |
| `playwrightServerPssKb` | {'int': 3148} |
| `playwrightWorkerPssKb` | {'int': 3148} |
| `sandHostPssKb` | {'int': 3148} |
| `sessionSyncPssKb` | {'int': 3148} |
| `storeFusePssKb` | {'int': 3148} |
| `supervisorPssKb` | {'int': 3148} |
| `systemdJournaldPssKb` | {'int': 3148} |
| `systemdOtherPssKb` | {'int': 3148} |
| `trustAnchorsPssKb` | {'int': 3148} |
| `uaGovernorPssKb` | {'int': 3148} |
| `unrecognizedNodeProcesses` | {'int': 3148} |
| `unrecognizedNodePssKb` | {'int': 3148} |
| `unrecognizedOtherPssKb` | {'int': 3148} |
| `webBotAuthPssKb` | {'int': 3148} |
| `websockifyPssKb` | {'int': 3148} |
| `windowRouterPssKb` | {'int': 3148} |
| `x11vncPssKb` | {'int': 3148} |
| `xfcePanelPssKb` | {'int': 3148} |
| `xfwm4PssKb` | {'int': 3148} |
| `xvfbPssKb` | {'int': 3148} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 638} |
| `kind` | {'str': 638} |
| `source` | {'str': 638} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3148 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
