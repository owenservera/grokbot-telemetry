# sandbox_telemetry_parse — 2027-01-01 23:11:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6860466 lines=9807
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4425 |
| `process_role_sample` | 4425 |
| `store_fuse_start` | 945 |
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
| `chromeBrowserPssKb` | {'int': 4425} |
| `chromeGpuPssKb` | {'int': 4425} |
| `chromeOtherPssKb` | {'int': 4425} |
| `chromeProcesses` | {'int': 4425} |
| `chromeProfiles` | {'int': 4425} |
| `chromeRendererMaxPssKb` | {'int': 4425} |
| `chromeRendererPssKb` | {'int': 4425} |
| `chromeRenderers` | {'int': 4425} |
| `chromeTabs` | {'int': 4425} |
| `chromeTabsProbedProfiles` | {'int': 4425} |
| `chromeUtilityPssKb` | {'int': 4425} |
| `desktopPssKb` | {'int': 4425} |
| `hostPssKb` | {'int': 4425} |
| `initMode` | {'str': 4425} |
| `kind` | {'str': 4425} |
| `memAvailableKb` | {'int': 4425} |
| `memTotalKb` | {'int': 4425} |
| `memoryTuning` | {'bool': 4425} |
| `otherPssKb` | {'int': 4425} |
| `processes` | {'int': 4425} |
| `pssFallbackProcesses` | {'int': 4425} |
| `pssShmemKb` | {'int': 4425} |
| `shmemKb` | {'int': 4425} |
| `systemdProcesses` | {'int': 4425} |
| `systemdPssKb` | {'int': 4425} |
| `tmpfsDevShmKb` | {'int': 4425} |
| `tmpfsOtherKb` | {'int': 4425} |
| `tmpfsRunKb` | {'int': 4425} |
| `tmpfsRunUserKb` | {'int': 4425} |
| `tmpfsTailnetKb` | {'int': 4425} |
| `tmpfsTotalUsedKb` | {'int': 4425} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4425} |
| `boundedLogPssKb` | {'int': 4425} |
| `boxNodeOtherPssKb` | {'int': 4425} |
| `boxSystemPssKb` | {'int': 4425} |
| `cookiePersistPssKb` | {'int': 4425} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4425} |
| `desktopOtherPssKb` | {'int': 4425} |
| `egressTunnelPssKb` | {'int': 4425} |
| `execDaemonPrimaryPssKb` | {'int': 4425} |
| `execDaemonWindowProcesses` | {'int': 4425} |
| `execDaemonWindowPssKb` | {'int': 4425} |
| `exitWatchPssKb` | {'int': 4425} |
| `kind` | {'str': 4425} |
| `memoryTuning` | {'bool': 4425} |
| `memoryWatchPssKb` | {'int': 4425} |
| `picomPssKb` | {'int': 4425} |
| `playwrightServerPssKb` | {'int': 4425} |
| `playwrightWorkerPssKb` | {'int': 4425} |
| `sandHostPssKb` | {'int': 4425} |
| `sessionSyncPssKb` | {'int': 4425} |
| `storeFusePssKb` | {'int': 4425} |
| `supervisorPssKb` | {'int': 4425} |
| `systemdJournaldPssKb` | {'int': 4425} |
| `systemdOtherPssKb` | {'int': 4425} |
| `trustAnchorsPssKb` | {'int': 4425} |
| `uaGovernorPssKb` | {'int': 4425} |
| `unrecognizedNodeProcesses` | {'int': 4425} |
| `unrecognizedNodePssKb` | {'int': 4425} |
| `unrecognizedOtherPssKb` | {'int': 4425} |
| `webBotAuthPssKb` | {'int': 4425} |
| `websockifyPssKb` | {'int': 4425} |
| `windowRouterPssKb` | {'int': 4425} |
| `x11vncPssKb` | {'int': 4425} |
| `xfcePanelPssKb` | {'int': 4425} |
| `xfwm4PssKb` | {'int': 4425} |
| `xvfbPssKb` | {'int': 4425} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 945} |
| `kind` | {'str': 945} |
| `source` | {'str': 945} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4425 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
