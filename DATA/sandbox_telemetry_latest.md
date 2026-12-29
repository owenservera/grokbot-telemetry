# sandbox_telemetry_parse — 2026-12-29 06:14:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1074720 lines=1537
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 693 |
| `process_role_sample` | 693 |
| `store_fuse_start` | 143 |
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
| `chromeBrowserPssKb` | {'int': 693} |
| `chromeGpuPssKb` | {'int': 693} |
| `chromeOtherPssKb` | {'int': 693} |
| `chromeProcesses` | {'int': 693} |
| `chromeProfiles` | {'int': 693} |
| `chromeRendererMaxPssKb` | {'int': 693} |
| `chromeRendererPssKb` | {'int': 693} |
| `chromeRenderers` | {'int': 693} |
| `chromeTabs` | {'int': 693} |
| `chromeTabsProbedProfiles` | {'int': 693} |
| `chromeUtilityPssKb` | {'int': 693} |
| `desktopPssKb` | {'int': 693} |
| `hostPssKb` | {'int': 693} |
| `initMode` | {'str': 693} |
| `kind` | {'str': 693} |
| `memAvailableKb` | {'int': 693} |
| `memTotalKb` | {'int': 693} |
| `memoryTuning` | {'bool': 693} |
| `otherPssKb` | {'int': 693} |
| `processes` | {'int': 693} |
| `pssFallbackProcesses` | {'int': 693} |
| `pssShmemKb` | {'int': 693} |
| `shmemKb` | {'int': 693} |
| `systemdProcesses` | {'int': 693} |
| `systemdPssKb` | {'int': 693} |
| `tmpfsDevShmKb` | {'int': 693} |
| `tmpfsOtherKb` | {'int': 693} |
| `tmpfsRunKb` | {'int': 693} |
| `tmpfsRunUserKb` | {'int': 693} |
| `tmpfsTailnetKb` | {'int': 693} |
| `tmpfsTotalUsedKb` | {'int': 693} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 693} |
| `boundedLogPssKb` | {'int': 693} |
| `boxNodeOtherPssKb` | {'int': 693} |
| `boxSystemPssKb` | {'int': 693} |
| `cookiePersistPssKb` | {'int': 693} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 693} |
| `desktopOtherPssKb` | {'int': 693} |
| `egressTunnelPssKb` | {'int': 693} |
| `execDaemonPrimaryPssKb` | {'int': 693} |
| `execDaemonWindowProcesses` | {'int': 693} |
| `execDaemonWindowPssKb` | {'int': 693} |
| `exitWatchPssKb` | {'int': 693} |
| `kind` | {'str': 693} |
| `memoryTuning` | {'bool': 693} |
| `memoryWatchPssKb` | {'int': 693} |
| `picomPssKb` | {'int': 693} |
| `playwrightServerPssKb` | {'int': 693} |
| `playwrightWorkerPssKb` | {'int': 693} |
| `sandHostPssKb` | {'int': 693} |
| `sessionSyncPssKb` | {'int': 693} |
| `storeFusePssKb` | {'int': 693} |
| `supervisorPssKb` | {'int': 693} |
| `systemdJournaldPssKb` | {'int': 693} |
| `systemdOtherPssKb` | {'int': 693} |
| `trustAnchorsPssKb` | {'int': 693} |
| `uaGovernorPssKb` | {'int': 693} |
| `unrecognizedNodeProcesses` | {'int': 693} |
| `unrecognizedNodePssKb` | {'int': 693} |
| `unrecognizedOtherPssKb` | {'int': 693} |
| `webBotAuthPssKb` | {'int': 693} |
| `websockifyPssKb` | {'int': 693} |
| `windowRouterPssKb` | {'int': 693} |
| `x11vncPssKb` | {'int': 693} |
| `xfcePanelPssKb` | {'int': 693} |
| `xfwm4PssKb` | {'int': 693} |
| `xvfbPssKb` | {'int': 693} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 143} |
| `kind` | {'str': 143} |
| `source` | {'str': 143} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=693 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
