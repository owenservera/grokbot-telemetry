# sandbox_telemetry_parse — 2027-01-01 19:16:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6610826 lines=9450
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4264 |
| `process_role_sample` | 4264 |
| `store_fuse_start` | 910 |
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
| `chromeBrowserPssKb` | {'int': 4264} |
| `chromeGpuPssKb` | {'int': 4264} |
| `chromeOtherPssKb` | {'int': 4264} |
| `chromeProcesses` | {'int': 4264} |
| `chromeProfiles` | {'int': 4264} |
| `chromeRendererMaxPssKb` | {'int': 4264} |
| `chromeRendererPssKb` | {'int': 4264} |
| `chromeRenderers` | {'int': 4264} |
| `chromeTabs` | {'int': 4264} |
| `chromeTabsProbedProfiles` | {'int': 4264} |
| `chromeUtilityPssKb` | {'int': 4264} |
| `desktopPssKb` | {'int': 4264} |
| `hostPssKb` | {'int': 4264} |
| `initMode` | {'str': 4264} |
| `kind` | {'str': 4264} |
| `memAvailableKb` | {'int': 4264} |
| `memTotalKb` | {'int': 4264} |
| `memoryTuning` | {'bool': 4264} |
| `otherPssKb` | {'int': 4264} |
| `processes` | {'int': 4264} |
| `pssFallbackProcesses` | {'int': 4264} |
| `pssShmemKb` | {'int': 4264} |
| `shmemKb` | {'int': 4264} |
| `systemdProcesses` | {'int': 4264} |
| `systemdPssKb` | {'int': 4264} |
| `tmpfsDevShmKb` | {'int': 4264} |
| `tmpfsOtherKb` | {'int': 4264} |
| `tmpfsRunKb` | {'int': 4264} |
| `tmpfsRunUserKb` | {'int': 4264} |
| `tmpfsTailnetKb` | {'int': 4264} |
| `tmpfsTotalUsedKb` | {'int': 4264} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4264} |
| `boundedLogPssKb` | {'int': 4264} |
| `boxNodeOtherPssKb` | {'int': 4264} |
| `boxSystemPssKb` | {'int': 4264} |
| `cookiePersistPssKb` | {'int': 4264} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4264} |
| `desktopOtherPssKb` | {'int': 4264} |
| `egressTunnelPssKb` | {'int': 4264} |
| `execDaemonPrimaryPssKb` | {'int': 4264} |
| `execDaemonWindowProcesses` | {'int': 4264} |
| `execDaemonWindowPssKb` | {'int': 4264} |
| `exitWatchPssKb` | {'int': 4264} |
| `kind` | {'str': 4264} |
| `memoryTuning` | {'bool': 4264} |
| `memoryWatchPssKb` | {'int': 4264} |
| `picomPssKb` | {'int': 4264} |
| `playwrightServerPssKb` | {'int': 4264} |
| `playwrightWorkerPssKb` | {'int': 4264} |
| `sandHostPssKb` | {'int': 4264} |
| `sessionSyncPssKb` | {'int': 4264} |
| `storeFusePssKb` | {'int': 4264} |
| `supervisorPssKb` | {'int': 4264} |
| `systemdJournaldPssKb` | {'int': 4264} |
| `systemdOtherPssKb` | {'int': 4264} |
| `trustAnchorsPssKb` | {'int': 4264} |
| `uaGovernorPssKb` | {'int': 4264} |
| `unrecognizedNodeProcesses` | {'int': 4264} |
| `unrecognizedNodePssKb` | {'int': 4264} |
| `unrecognizedOtherPssKb` | {'int': 4264} |
| `webBotAuthPssKb` | {'int': 4264} |
| `websockifyPssKb` | {'int': 4264} |
| `windowRouterPssKb` | {'int': 4264} |
| `x11vncPssKb` | {'int': 4264} |
| `xfcePanelPssKb` | {'int': 4264} |
| `xfwm4PssKb` | {'int': 4264} |
| `xvfbPssKb` | {'int': 4264} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 910} |
| `kind` | {'str': 910} |
| `source` | {'str': 910} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4264 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
