# sandbox_telemetry_parse — 2026-12-30 09:52:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2923033 lines=4148
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1887 |
| `process_role_sample` | 1887 |
| `store_fuse_start` | 366 |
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
| `chromeBrowserPssKb` | {'int': 1887} |
| `chromeGpuPssKb` | {'int': 1887} |
| `chromeOtherPssKb` | {'int': 1887} |
| `chromeProcesses` | {'int': 1887} |
| `chromeProfiles` | {'int': 1887} |
| `chromeRendererMaxPssKb` | {'int': 1887} |
| `chromeRendererPssKb` | {'int': 1887} |
| `chromeRenderers` | {'int': 1887} |
| `chromeTabs` | {'int': 1887} |
| `chromeTabsProbedProfiles` | {'int': 1887} |
| `chromeUtilityPssKb` | {'int': 1887} |
| `desktopPssKb` | {'int': 1887} |
| `hostPssKb` | {'int': 1887} |
| `initMode` | {'str': 1887} |
| `kind` | {'str': 1887} |
| `memAvailableKb` | {'int': 1887} |
| `memTotalKb` | {'int': 1887} |
| `memoryTuning` | {'bool': 1887} |
| `otherPssKb` | {'int': 1887} |
| `processes` | {'int': 1887} |
| `pssFallbackProcesses` | {'int': 1887} |
| `pssShmemKb` | {'int': 1887} |
| `shmemKb` | {'int': 1887} |
| `systemdProcesses` | {'int': 1887} |
| `systemdPssKb` | {'int': 1887} |
| `tmpfsDevShmKb` | {'int': 1887} |
| `tmpfsOtherKb` | {'int': 1887} |
| `tmpfsRunKb` | {'int': 1887} |
| `tmpfsRunUserKb` | {'int': 1887} |
| `tmpfsTailnetKb` | {'int': 1887} |
| `tmpfsTotalUsedKb` | {'int': 1887} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1887} |
| `boundedLogPssKb` | {'int': 1887} |
| `boxNodeOtherPssKb` | {'int': 1887} |
| `boxSystemPssKb` | {'int': 1887} |
| `cookiePersistPssKb` | {'int': 1887} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1887} |
| `desktopOtherPssKb` | {'int': 1887} |
| `egressTunnelPssKb` | {'int': 1887} |
| `execDaemonPrimaryPssKb` | {'int': 1887} |
| `execDaemonWindowProcesses` | {'int': 1887} |
| `execDaemonWindowPssKb` | {'int': 1887} |
| `exitWatchPssKb` | {'int': 1887} |
| `kind` | {'str': 1887} |
| `memoryTuning` | {'bool': 1887} |
| `memoryWatchPssKb` | {'int': 1887} |
| `picomPssKb` | {'int': 1887} |
| `playwrightServerPssKb` | {'int': 1887} |
| `playwrightWorkerPssKb` | {'int': 1887} |
| `sandHostPssKb` | {'int': 1887} |
| `sessionSyncPssKb` | {'int': 1887} |
| `storeFusePssKb` | {'int': 1887} |
| `supervisorPssKb` | {'int': 1887} |
| `systemdJournaldPssKb` | {'int': 1887} |
| `systemdOtherPssKb` | {'int': 1887} |
| `trustAnchorsPssKb` | {'int': 1887} |
| `uaGovernorPssKb` | {'int': 1887} |
| `unrecognizedNodeProcesses` | {'int': 1887} |
| `unrecognizedNodePssKb` | {'int': 1887} |
| `unrecognizedOtherPssKb` | {'int': 1887} |
| `webBotAuthPssKb` | {'int': 1887} |
| `websockifyPssKb` | {'int': 1887} |
| `windowRouterPssKb` | {'int': 1887} |
| `x11vncPssKb` | {'int': 1887} |
| `xfcePanelPssKb` | {'int': 1887} |
| `xfwm4PssKb` | {'int': 1887} |
| `xvfbPssKb` | {'int': 1887} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 366} |
| `kind` | {'str': 366} |
| `source` | {'str': 366} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1887 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
