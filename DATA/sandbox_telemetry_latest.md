# sandbox_telemetry_parse — 2027-01-01 05:24:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5724761 lines=8173
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3693 |
| `process_role_sample` | 3693 |
| `store_fuse_start` | 775 |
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
| `chromeBrowserPssKb` | {'int': 3693} |
| `chromeGpuPssKb` | {'int': 3693} |
| `chromeOtherPssKb` | {'int': 3693} |
| `chromeProcesses` | {'int': 3693} |
| `chromeProfiles` | {'int': 3693} |
| `chromeRendererMaxPssKb` | {'int': 3693} |
| `chromeRendererPssKb` | {'int': 3693} |
| `chromeRenderers` | {'int': 3693} |
| `chromeTabs` | {'int': 3693} |
| `chromeTabsProbedProfiles` | {'int': 3693} |
| `chromeUtilityPssKb` | {'int': 3693} |
| `desktopPssKb` | {'int': 3693} |
| `hostPssKb` | {'int': 3693} |
| `initMode` | {'str': 3693} |
| `kind` | {'str': 3693} |
| `memAvailableKb` | {'int': 3693} |
| `memTotalKb` | {'int': 3693} |
| `memoryTuning` | {'bool': 3693} |
| `otherPssKb` | {'int': 3693} |
| `processes` | {'int': 3693} |
| `pssFallbackProcesses` | {'int': 3693} |
| `pssShmemKb` | {'int': 3693} |
| `shmemKb` | {'int': 3693} |
| `systemdProcesses` | {'int': 3693} |
| `systemdPssKb` | {'int': 3693} |
| `tmpfsDevShmKb` | {'int': 3693} |
| `tmpfsOtherKb` | {'int': 3693} |
| `tmpfsRunKb` | {'int': 3693} |
| `tmpfsRunUserKb` | {'int': 3693} |
| `tmpfsTailnetKb` | {'int': 3693} |
| `tmpfsTotalUsedKb` | {'int': 3693} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3693} |
| `boundedLogPssKb` | {'int': 3693} |
| `boxNodeOtherPssKb` | {'int': 3693} |
| `boxSystemPssKb` | {'int': 3693} |
| `cookiePersistPssKb` | {'int': 3693} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3693} |
| `desktopOtherPssKb` | {'int': 3693} |
| `egressTunnelPssKb` | {'int': 3693} |
| `execDaemonPrimaryPssKb` | {'int': 3693} |
| `execDaemonWindowProcesses` | {'int': 3693} |
| `execDaemonWindowPssKb` | {'int': 3693} |
| `exitWatchPssKb` | {'int': 3693} |
| `kind` | {'str': 3693} |
| `memoryTuning` | {'bool': 3693} |
| `memoryWatchPssKb` | {'int': 3693} |
| `picomPssKb` | {'int': 3693} |
| `playwrightServerPssKb` | {'int': 3693} |
| `playwrightWorkerPssKb` | {'int': 3693} |
| `sandHostPssKb` | {'int': 3693} |
| `sessionSyncPssKb` | {'int': 3693} |
| `storeFusePssKb` | {'int': 3693} |
| `supervisorPssKb` | {'int': 3693} |
| `systemdJournaldPssKb` | {'int': 3693} |
| `systemdOtherPssKb` | {'int': 3693} |
| `trustAnchorsPssKb` | {'int': 3693} |
| `uaGovernorPssKb` | {'int': 3693} |
| `unrecognizedNodeProcesses` | {'int': 3693} |
| `unrecognizedNodePssKb` | {'int': 3693} |
| `unrecognizedOtherPssKb` | {'int': 3693} |
| `webBotAuthPssKb` | {'int': 3693} |
| `websockifyPssKb` | {'int': 3693} |
| `windowRouterPssKb` | {'int': 3693} |
| `x11vncPssKb` | {'int': 3693} |
| `xfcePanelPssKb` | {'int': 3693} |
| `xfwm4PssKb` | {'int': 3693} |
| `xvfbPssKb` | {'int': 3693} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 775} |
| `kind` | {'str': 775} |
| `source` | {'str': 775} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3693 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
