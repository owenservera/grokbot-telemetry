# sandbox_telemetry_parse — 2026-12-31 04:56:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4159113 lines=5919
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2684 |
| `process_role_sample` | 2684 |
| `store_fuse_start` | 539 |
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
| `chromeBrowserPssKb` | {'int': 2684} |
| `chromeGpuPssKb` | {'int': 2684} |
| `chromeOtherPssKb` | {'int': 2684} |
| `chromeProcesses` | {'int': 2684} |
| `chromeProfiles` | {'int': 2684} |
| `chromeRendererMaxPssKb` | {'int': 2684} |
| `chromeRendererPssKb` | {'int': 2684} |
| `chromeRenderers` | {'int': 2684} |
| `chromeTabs` | {'int': 2684} |
| `chromeTabsProbedProfiles` | {'int': 2684} |
| `chromeUtilityPssKb` | {'int': 2684} |
| `desktopPssKb` | {'int': 2684} |
| `hostPssKb` | {'int': 2684} |
| `initMode` | {'str': 2684} |
| `kind` | {'str': 2684} |
| `memAvailableKb` | {'int': 2684} |
| `memTotalKb` | {'int': 2684} |
| `memoryTuning` | {'bool': 2684} |
| `otherPssKb` | {'int': 2684} |
| `processes` | {'int': 2684} |
| `pssFallbackProcesses` | {'int': 2684} |
| `pssShmemKb` | {'int': 2684} |
| `shmemKb` | {'int': 2684} |
| `systemdProcesses` | {'int': 2684} |
| `systemdPssKb` | {'int': 2684} |
| `tmpfsDevShmKb` | {'int': 2684} |
| `tmpfsOtherKb` | {'int': 2684} |
| `tmpfsRunKb` | {'int': 2684} |
| `tmpfsRunUserKb` | {'int': 2684} |
| `tmpfsTailnetKb` | {'int': 2684} |
| `tmpfsTotalUsedKb` | {'int': 2684} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2684} |
| `boundedLogPssKb` | {'int': 2684} |
| `boxNodeOtherPssKb` | {'int': 2684} |
| `boxSystemPssKb` | {'int': 2684} |
| `cookiePersistPssKb` | {'int': 2684} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2684} |
| `desktopOtherPssKb` | {'int': 2684} |
| `egressTunnelPssKb` | {'int': 2684} |
| `execDaemonPrimaryPssKb` | {'int': 2684} |
| `execDaemonWindowProcesses` | {'int': 2684} |
| `execDaemonWindowPssKb` | {'int': 2684} |
| `exitWatchPssKb` | {'int': 2684} |
| `kind` | {'str': 2684} |
| `memoryTuning` | {'bool': 2684} |
| `memoryWatchPssKb` | {'int': 2684} |
| `picomPssKb` | {'int': 2684} |
| `playwrightServerPssKb` | {'int': 2684} |
| `playwrightWorkerPssKb` | {'int': 2684} |
| `sandHostPssKb` | {'int': 2684} |
| `sessionSyncPssKb` | {'int': 2684} |
| `storeFusePssKb` | {'int': 2684} |
| `supervisorPssKb` | {'int': 2684} |
| `systemdJournaldPssKb` | {'int': 2684} |
| `systemdOtherPssKb` | {'int': 2684} |
| `trustAnchorsPssKb` | {'int': 2684} |
| `uaGovernorPssKb` | {'int': 2684} |
| `unrecognizedNodeProcesses` | {'int': 2684} |
| `unrecognizedNodePssKb` | {'int': 2684} |
| `unrecognizedOtherPssKb` | {'int': 2684} |
| `webBotAuthPssKb` | {'int': 2684} |
| `websockifyPssKb` | {'int': 2684} |
| `windowRouterPssKb` | {'int': 2684} |
| `x11vncPssKb` | {'int': 2684} |
| `xfcePanelPssKb` | {'int': 2684} |
| `xfwm4PssKb` | {'int': 2684} |
| `xvfbPssKb` | {'int': 2684} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 539} |
| `kind` | {'str': 539} |
| `source` | {'str': 539} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2684 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
