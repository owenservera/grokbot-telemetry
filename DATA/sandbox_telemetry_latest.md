# sandbox_telemetry_parse — 2027-01-02 06:32:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7349908 lines=10500
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4741 |
| `process_role_sample` | 4741 |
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
| `chromeBrowserPssKb` | {'int': 4741} |
| `chromeGpuPssKb` | {'int': 4741} |
| `chromeOtherPssKb` | {'int': 4741} |
| `chromeProcesses` | {'int': 4741} |
| `chromeProfiles` | {'int': 4741} |
| `chromeRendererMaxPssKb` | {'int': 4741} |
| `chromeRendererPssKb` | {'int': 4741} |
| `chromeRenderers` | {'int': 4741} |
| `chromeTabs` | {'int': 4741} |
| `chromeTabsProbedProfiles` | {'int': 4741} |
| `chromeUtilityPssKb` | {'int': 4741} |
| `desktopPssKb` | {'int': 4741} |
| `hostPssKb` | {'int': 4741} |
| `initMode` | {'str': 4741} |
| `kind` | {'str': 4741} |
| `memAvailableKb` | {'int': 4741} |
| `memTotalKb` | {'int': 4741} |
| `memoryTuning` | {'bool': 4741} |
| `otherPssKb` | {'int': 4741} |
| `processes` | {'int': 4741} |
| `pssFallbackProcesses` | {'int': 4741} |
| `pssShmemKb` | {'int': 4741} |
| `shmemKb` | {'int': 4741} |
| `systemdProcesses` | {'int': 4741} |
| `systemdPssKb` | {'int': 4741} |
| `tmpfsDevShmKb` | {'int': 4741} |
| `tmpfsOtherKb` | {'int': 4741} |
| `tmpfsRunKb` | {'int': 4741} |
| `tmpfsRunUserKb` | {'int': 4741} |
| `tmpfsTailnetKb` | {'int': 4741} |
| `tmpfsTotalUsedKb` | {'int': 4741} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4741} |
| `boundedLogPssKb` | {'int': 4741} |
| `boxNodeOtherPssKb` | {'int': 4741} |
| `boxSystemPssKb` | {'int': 4741} |
| `cookiePersistPssKb` | {'int': 4741} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4741} |
| `desktopOtherPssKb` | {'int': 4741} |
| `egressTunnelPssKb` | {'int': 4741} |
| `execDaemonPrimaryPssKb` | {'int': 4741} |
| `execDaemonWindowProcesses` | {'int': 4741} |
| `execDaemonWindowPssKb` | {'int': 4741} |
| `exitWatchPssKb` | {'int': 4741} |
| `kind` | {'str': 4741} |
| `memoryTuning` | {'bool': 4741} |
| `memoryWatchPssKb` | {'int': 4741} |
| `picomPssKb` | {'int': 4741} |
| `playwrightServerPssKb` | {'int': 4741} |
| `playwrightWorkerPssKb` | {'int': 4741} |
| `sandHostPssKb` | {'int': 4741} |
| `sessionSyncPssKb` | {'int': 4741} |
| `storeFusePssKb` | {'int': 4741} |
| `supervisorPssKb` | {'int': 4741} |
| `systemdJournaldPssKb` | {'int': 4741} |
| `systemdOtherPssKb` | {'int': 4741} |
| `trustAnchorsPssKb` | {'int': 4741} |
| `uaGovernorPssKb` | {'int': 4741} |
| `unrecognizedNodeProcesses` | {'int': 4741} |
| `unrecognizedNodePssKb` | {'int': 4741} |
| `unrecognizedOtherPssKb` | {'int': 4741} |
| `webBotAuthPssKb` | {'int': 4741} |
| `websockifyPssKb` | {'int': 4741} |
| `windowRouterPssKb` | {'int': 4741} |
| `x11vncPssKb` | {'int': 4741} |
| `xfcePanelPssKb` | {'int': 4741} |
| `xfwm4PssKb` | {'int': 4741} |
| `xvfbPssKb` | {'int': 4741} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1006} |
| `kind` | {'str': 1006} |
| `source` | {'str': 1006} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4741 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
