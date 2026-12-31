# sandbox_telemetry_parse — 2026-12-31 07:21:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4318601 lines=6144
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2787 |
| `process_role_sample` | 2787 |
| `store_fuse_start` | 558 |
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
| `chromeBrowserPssKb` | {'int': 2787} |
| `chromeGpuPssKb` | {'int': 2787} |
| `chromeOtherPssKb` | {'int': 2787} |
| `chromeProcesses` | {'int': 2787} |
| `chromeProfiles` | {'int': 2787} |
| `chromeRendererMaxPssKb` | {'int': 2787} |
| `chromeRendererPssKb` | {'int': 2787} |
| `chromeRenderers` | {'int': 2787} |
| `chromeTabs` | {'int': 2787} |
| `chromeTabsProbedProfiles` | {'int': 2787} |
| `chromeUtilityPssKb` | {'int': 2787} |
| `desktopPssKb` | {'int': 2787} |
| `hostPssKb` | {'int': 2787} |
| `initMode` | {'str': 2787} |
| `kind` | {'str': 2787} |
| `memAvailableKb` | {'int': 2787} |
| `memTotalKb` | {'int': 2787} |
| `memoryTuning` | {'bool': 2787} |
| `otherPssKb` | {'int': 2787} |
| `processes` | {'int': 2787} |
| `pssFallbackProcesses` | {'int': 2787} |
| `pssShmemKb` | {'int': 2787} |
| `shmemKb` | {'int': 2787} |
| `systemdProcesses` | {'int': 2787} |
| `systemdPssKb` | {'int': 2787} |
| `tmpfsDevShmKb` | {'int': 2787} |
| `tmpfsOtherKb` | {'int': 2787} |
| `tmpfsRunKb` | {'int': 2787} |
| `tmpfsRunUserKb` | {'int': 2787} |
| `tmpfsTailnetKb` | {'int': 2787} |
| `tmpfsTotalUsedKb` | {'int': 2787} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2787} |
| `boundedLogPssKb` | {'int': 2787} |
| `boxNodeOtherPssKb` | {'int': 2787} |
| `boxSystemPssKb` | {'int': 2787} |
| `cookiePersistPssKb` | {'int': 2787} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2787} |
| `desktopOtherPssKb` | {'int': 2787} |
| `egressTunnelPssKb` | {'int': 2787} |
| `execDaemonPrimaryPssKb` | {'int': 2787} |
| `execDaemonWindowProcesses` | {'int': 2787} |
| `execDaemonWindowPssKb` | {'int': 2787} |
| `exitWatchPssKb` | {'int': 2787} |
| `kind` | {'str': 2787} |
| `memoryTuning` | {'bool': 2787} |
| `memoryWatchPssKb` | {'int': 2787} |
| `picomPssKb` | {'int': 2787} |
| `playwrightServerPssKb` | {'int': 2787} |
| `playwrightWorkerPssKb` | {'int': 2787} |
| `sandHostPssKb` | {'int': 2787} |
| `sessionSyncPssKb` | {'int': 2787} |
| `storeFusePssKb` | {'int': 2787} |
| `supervisorPssKb` | {'int': 2787} |
| `systemdJournaldPssKb` | {'int': 2787} |
| `systemdOtherPssKb` | {'int': 2787} |
| `trustAnchorsPssKb` | {'int': 2787} |
| `uaGovernorPssKb` | {'int': 2787} |
| `unrecognizedNodeProcesses` | {'int': 2787} |
| `unrecognizedNodePssKb` | {'int': 2787} |
| `unrecognizedOtherPssKb` | {'int': 2787} |
| `webBotAuthPssKb` | {'int': 2787} |
| `websockifyPssKb` | {'int': 2787} |
| `windowRouterPssKb` | {'int': 2787} |
| `x11vncPssKb` | {'int': 2787} |
| `xfcePanelPssKb` | {'int': 2787} |
| `xfwm4PssKb` | {'int': 2787} |
| `xvfbPssKb` | {'int': 2787} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 558} |
| `kind` | {'str': 558} |
| `source` | {'str': 558} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2787 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
