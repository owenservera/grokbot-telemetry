# sandbox_telemetry_parse — 2027-01-02 06:28:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7343767 lines=10492
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4737 |
| `process_role_sample` | 4737 |
| `store_fuse_start` | 1006 |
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
| `chromeBrowserPssKb` | {'int': 4737} |
| `chromeGpuPssKb` | {'int': 4737} |
| `chromeOtherPssKb` | {'int': 4737} |
| `chromeProcesses` | {'int': 4737} |
| `chromeProfiles` | {'int': 4737} |
| `chromeRendererMaxPssKb` | {'int': 4737} |
| `chromeRendererPssKb` | {'int': 4737} |
| `chromeRenderers` | {'int': 4737} |
| `chromeTabs` | {'int': 4737} |
| `chromeTabsProbedProfiles` | {'int': 4737} |
| `chromeUtilityPssKb` | {'int': 4737} |
| `desktopPssKb` | {'int': 4737} |
| `hostPssKb` | {'int': 4737} |
| `initMode` | {'str': 4737} |
| `kind` | {'str': 4737} |
| `memAvailableKb` | {'int': 4737} |
| `memTotalKb` | {'int': 4737} |
| `memoryTuning` | {'bool': 4737} |
| `otherPssKb` | {'int': 4737} |
| `processes` | {'int': 4737} |
| `pssFallbackProcesses` | {'int': 4737} |
| `pssShmemKb` | {'int': 4737} |
| `shmemKb` | {'int': 4737} |
| `systemdProcesses` | {'int': 4737} |
| `systemdPssKb` | {'int': 4737} |
| `tmpfsDevShmKb` | {'int': 4737} |
| `tmpfsOtherKb` | {'int': 4737} |
| `tmpfsRunKb` | {'int': 4737} |
| `tmpfsRunUserKb` | {'int': 4737} |
| `tmpfsTailnetKb` | {'int': 4737} |
| `tmpfsTotalUsedKb` | {'int': 4737} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4737} |
| `boundedLogPssKb` | {'int': 4737} |
| `boxNodeOtherPssKb` | {'int': 4737} |
| `boxSystemPssKb` | {'int': 4737} |
| `cookiePersistPssKb` | {'int': 4737} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4737} |
| `desktopOtherPssKb` | {'int': 4737} |
| `egressTunnelPssKb` | {'int': 4737} |
| `execDaemonPrimaryPssKb` | {'int': 4737} |
| `execDaemonWindowProcesses` | {'int': 4737} |
| `execDaemonWindowPssKb` | {'int': 4737} |
| `exitWatchPssKb` | {'int': 4737} |
| `kind` | {'str': 4737} |
| `memoryTuning` | {'bool': 4737} |
| `memoryWatchPssKb` | {'int': 4737} |
| `picomPssKb` | {'int': 4737} |
| `playwrightServerPssKb` | {'int': 4737} |
| `playwrightWorkerPssKb` | {'int': 4737} |
| `sandHostPssKb` | {'int': 4737} |
| `sessionSyncPssKb` | {'int': 4737} |
| `storeFusePssKb` | {'int': 4737} |
| `supervisorPssKb` | {'int': 4737} |
| `systemdJournaldPssKb` | {'int': 4737} |
| `systemdOtherPssKb` | {'int': 4737} |
| `trustAnchorsPssKb` | {'int': 4737} |
| `uaGovernorPssKb` | {'int': 4737} |
| `unrecognizedNodeProcesses` | {'int': 4737} |
| `unrecognizedNodePssKb` | {'int': 4737} |
| `unrecognizedOtherPssKb` | {'int': 4737} |
| `webBotAuthPssKb` | {'int': 4737} |
| `websockifyPssKb` | {'int': 4737} |
| `windowRouterPssKb` | {'int': 4737} |
| `x11vncPssKb` | {'int': 4737} |
| `xfcePanelPssKb` | {'int': 4737} |
| `xfwm4PssKb` | {'int': 4737} |
| `xvfbPssKb` | {'int': 4737} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1006} |
| `kind` | {'str': 1006} |
| `source` | {'str': 1006} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4737 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
