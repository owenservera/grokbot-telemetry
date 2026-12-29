# sandbox_telemetry_parse — 2026-12-29 06:21:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1082534 lines=1549
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 698 |
| `process_role_sample` | 698 |
| `store_fuse_start` | 145 |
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
| `chromeBrowserPssKb` | {'int': 698} |
| `chromeGpuPssKb` | {'int': 698} |
| `chromeOtherPssKb` | {'int': 698} |
| `chromeProcesses` | {'int': 698} |
| `chromeProfiles` | {'int': 698} |
| `chromeRendererMaxPssKb` | {'int': 698} |
| `chromeRendererPssKb` | {'int': 698} |
| `chromeRenderers` | {'int': 698} |
| `chromeTabs` | {'int': 698} |
| `chromeTabsProbedProfiles` | {'int': 698} |
| `chromeUtilityPssKb` | {'int': 698} |
| `desktopPssKb` | {'int': 698} |
| `hostPssKb` | {'int': 698} |
| `initMode` | {'str': 698} |
| `kind` | {'str': 698} |
| `memAvailableKb` | {'int': 698} |
| `memTotalKb` | {'int': 698} |
| `memoryTuning` | {'bool': 698} |
| `otherPssKb` | {'int': 698} |
| `processes` | {'int': 698} |
| `pssFallbackProcesses` | {'int': 698} |
| `pssShmemKb` | {'int': 698} |
| `shmemKb` | {'int': 698} |
| `systemdProcesses` | {'int': 698} |
| `systemdPssKb` | {'int': 698} |
| `tmpfsDevShmKb` | {'int': 698} |
| `tmpfsOtherKb` | {'int': 698} |
| `tmpfsRunKb` | {'int': 698} |
| `tmpfsRunUserKb` | {'int': 698} |
| `tmpfsTailnetKb` | {'int': 698} |
| `tmpfsTotalUsedKb` | {'int': 698} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 698} |
| `boundedLogPssKb` | {'int': 698} |
| `boxNodeOtherPssKb` | {'int': 698} |
| `boxSystemPssKb` | {'int': 698} |
| `cookiePersistPssKb` | {'int': 698} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 698} |
| `desktopOtherPssKb` | {'int': 698} |
| `egressTunnelPssKb` | {'int': 698} |
| `execDaemonPrimaryPssKb` | {'int': 698} |
| `execDaemonWindowProcesses` | {'int': 698} |
| `execDaemonWindowPssKb` | {'int': 698} |
| `exitWatchPssKb` | {'int': 698} |
| `kind` | {'str': 698} |
| `memoryTuning` | {'bool': 698} |
| `memoryWatchPssKb` | {'int': 698} |
| `picomPssKb` | {'int': 698} |
| `playwrightServerPssKb` | {'int': 698} |
| `playwrightWorkerPssKb` | {'int': 698} |
| `sandHostPssKb` | {'int': 698} |
| `sessionSyncPssKb` | {'int': 698} |
| `storeFusePssKb` | {'int': 698} |
| `supervisorPssKb` | {'int': 698} |
| `systemdJournaldPssKb` | {'int': 698} |
| `systemdOtherPssKb` | {'int': 698} |
| `trustAnchorsPssKb` | {'int': 698} |
| `uaGovernorPssKb` | {'int': 698} |
| `unrecognizedNodeProcesses` | {'int': 698} |
| `unrecognizedNodePssKb` | {'int': 698} |
| `unrecognizedOtherPssKb` | {'int': 698} |
| `webBotAuthPssKb` | {'int': 698} |
| `websockifyPssKb` | {'int': 698} |
| `windowRouterPssKb` | {'int': 698} |
| `x11vncPssKb` | {'int': 698} |
| `xfcePanelPssKb` | {'int': 698} |
| `xfwm4PssKb` | {'int': 698} |
| `xvfbPssKb` | {'int': 698} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 145} |
| `kind` | {'str': 145} |
| `source` | {'str': 145} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=698 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
