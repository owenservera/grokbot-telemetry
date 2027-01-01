# sandbox_telemetry_parse — 2027-01-01 08:28:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5934065 lines=8472
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3828 |
| `process_role_sample` | 3828 |
| `store_fuse_start` | 804 |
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
| `chromeBrowserPssKb` | {'int': 3828} |
| `chromeGpuPssKb` | {'int': 3828} |
| `chromeOtherPssKb` | {'int': 3828} |
| `chromeProcesses` | {'int': 3828} |
| `chromeProfiles` | {'int': 3828} |
| `chromeRendererMaxPssKb` | {'int': 3828} |
| `chromeRendererPssKb` | {'int': 3828} |
| `chromeRenderers` | {'int': 3828} |
| `chromeTabs` | {'int': 3828} |
| `chromeTabsProbedProfiles` | {'int': 3828} |
| `chromeUtilityPssKb` | {'int': 3828} |
| `desktopPssKb` | {'int': 3828} |
| `hostPssKb` | {'int': 3828} |
| `initMode` | {'str': 3828} |
| `kind` | {'str': 3828} |
| `memAvailableKb` | {'int': 3828} |
| `memTotalKb` | {'int': 3828} |
| `memoryTuning` | {'bool': 3828} |
| `otherPssKb` | {'int': 3828} |
| `processes` | {'int': 3828} |
| `pssFallbackProcesses` | {'int': 3828} |
| `pssShmemKb` | {'int': 3828} |
| `shmemKb` | {'int': 3828} |
| `systemdProcesses` | {'int': 3828} |
| `systemdPssKb` | {'int': 3828} |
| `tmpfsDevShmKb` | {'int': 3828} |
| `tmpfsOtherKb` | {'int': 3828} |
| `tmpfsRunKb` | {'int': 3828} |
| `tmpfsRunUserKb` | {'int': 3828} |
| `tmpfsTailnetKb` | {'int': 3828} |
| `tmpfsTotalUsedKb` | {'int': 3828} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3828} |
| `boundedLogPssKb` | {'int': 3828} |
| `boxNodeOtherPssKb` | {'int': 3828} |
| `boxSystemPssKb` | {'int': 3828} |
| `cookiePersistPssKb` | {'int': 3828} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3828} |
| `desktopOtherPssKb` | {'int': 3828} |
| `egressTunnelPssKb` | {'int': 3828} |
| `execDaemonPrimaryPssKb` | {'int': 3828} |
| `execDaemonWindowProcesses` | {'int': 3828} |
| `execDaemonWindowPssKb` | {'int': 3828} |
| `exitWatchPssKb` | {'int': 3828} |
| `kind` | {'str': 3828} |
| `memoryTuning` | {'bool': 3828} |
| `memoryWatchPssKb` | {'int': 3828} |
| `picomPssKb` | {'int': 3828} |
| `playwrightServerPssKb` | {'int': 3828} |
| `playwrightWorkerPssKb` | {'int': 3828} |
| `sandHostPssKb` | {'int': 3828} |
| `sessionSyncPssKb` | {'int': 3828} |
| `storeFusePssKb` | {'int': 3828} |
| `supervisorPssKb` | {'int': 3828} |
| `systemdJournaldPssKb` | {'int': 3828} |
| `systemdOtherPssKb` | {'int': 3828} |
| `trustAnchorsPssKb` | {'int': 3828} |
| `uaGovernorPssKb` | {'int': 3828} |
| `unrecognizedNodeProcesses` | {'int': 3828} |
| `unrecognizedNodePssKb` | {'int': 3828} |
| `unrecognizedOtherPssKb` | {'int': 3828} |
| `webBotAuthPssKb` | {'int': 3828} |
| `websockifyPssKb` | {'int': 3828} |
| `windowRouterPssKb` | {'int': 3828} |
| `x11vncPssKb` | {'int': 3828} |
| `xfcePanelPssKb` | {'int': 3828} |
| `xfwm4PssKb` | {'int': 3828} |
| `xvfbPssKb` | {'int': 3828} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 804} |
| `kind` | {'str': 804} |
| `source` | {'str': 804} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3828 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
