# sandbox_telemetry_parse — 2027-01-01 09:32:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5996386 lines=8565
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3868 |
| `process_role_sample` | 3868 |
| `store_fuse_start` | 817 |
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
| `chromeBrowserPssKb` | {'int': 3868} |
| `chromeGpuPssKb` | {'int': 3868} |
| `chromeOtherPssKb` | {'int': 3868} |
| `chromeProcesses` | {'int': 3868} |
| `chromeProfiles` | {'int': 3868} |
| `chromeRendererMaxPssKb` | {'int': 3868} |
| `chromeRendererPssKb` | {'int': 3868} |
| `chromeRenderers` | {'int': 3868} |
| `chromeTabs` | {'int': 3868} |
| `chromeTabsProbedProfiles` | {'int': 3868} |
| `chromeUtilityPssKb` | {'int': 3868} |
| `desktopPssKb` | {'int': 3868} |
| `hostPssKb` | {'int': 3868} |
| `initMode` | {'str': 3868} |
| `kind` | {'str': 3868} |
| `memAvailableKb` | {'int': 3868} |
| `memTotalKb` | {'int': 3868} |
| `memoryTuning` | {'bool': 3868} |
| `otherPssKb` | {'int': 3868} |
| `processes` | {'int': 3868} |
| `pssFallbackProcesses` | {'int': 3868} |
| `pssShmemKb` | {'int': 3868} |
| `shmemKb` | {'int': 3868} |
| `systemdProcesses` | {'int': 3868} |
| `systemdPssKb` | {'int': 3868} |
| `tmpfsDevShmKb` | {'int': 3868} |
| `tmpfsOtherKb` | {'int': 3868} |
| `tmpfsRunKb` | {'int': 3868} |
| `tmpfsRunUserKb` | {'int': 3868} |
| `tmpfsTailnetKb` | {'int': 3868} |
| `tmpfsTotalUsedKb` | {'int': 3868} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3868} |
| `boundedLogPssKb` | {'int': 3868} |
| `boxNodeOtherPssKb` | {'int': 3868} |
| `boxSystemPssKb` | {'int': 3868} |
| `cookiePersistPssKb` | {'int': 3868} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3868} |
| `desktopOtherPssKb` | {'int': 3868} |
| `egressTunnelPssKb` | {'int': 3868} |
| `execDaemonPrimaryPssKb` | {'int': 3868} |
| `execDaemonWindowProcesses` | {'int': 3868} |
| `execDaemonWindowPssKb` | {'int': 3868} |
| `exitWatchPssKb` | {'int': 3868} |
| `kind` | {'str': 3868} |
| `memoryTuning` | {'bool': 3868} |
| `memoryWatchPssKb` | {'int': 3868} |
| `picomPssKb` | {'int': 3868} |
| `playwrightServerPssKb` | {'int': 3868} |
| `playwrightWorkerPssKb` | {'int': 3868} |
| `sandHostPssKb` | {'int': 3868} |
| `sessionSyncPssKb` | {'int': 3868} |
| `storeFusePssKb` | {'int': 3868} |
| `supervisorPssKb` | {'int': 3868} |
| `systemdJournaldPssKb` | {'int': 3868} |
| `systemdOtherPssKb` | {'int': 3868} |
| `trustAnchorsPssKb` | {'int': 3868} |
| `uaGovernorPssKb` | {'int': 3868} |
| `unrecognizedNodeProcesses` | {'int': 3868} |
| `unrecognizedNodePssKb` | {'int': 3868} |
| `unrecognizedOtherPssKb` | {'int': 3868} |
| `webBotAuthPssKb` | {'int': 3868} |
| `websockifyPssKb` | {'int': 3868} |
| `windowRouterPssKb` | {'int': 3868} |
| `x11vncPssKb` | {'int': 3868} |
| `xfcePanelPssKb` | {'int': 3868} |
| `xfwm4PssKb` | {'int': 3868} |
| `xvfbPssKb` | {'int': 3868} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 817} |
| `kind` | {'str': 817} |
| `source` | {'str': 817} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3868 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
