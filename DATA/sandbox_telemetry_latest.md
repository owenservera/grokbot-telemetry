# sandbox_telemetry_parse — 2027-01-02 12:54:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7765520 lines=11095
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5009 |
| `process_role_sample` | 5009 |
| `store_fuse_start` | 1065 |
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
| `chromeBrowserPssKb` | {'int': 5009} |
| `chromeGpuPssKb` | {'int': 5009} |
| `chromeOtherPssKb` | {'int': 5009} |
| `chromeProcesses` | {'int': 5009} |
| `chromeProfiles` | {'int': 5009} |
| `chromeRendererMaxPssKb` | {'int': 5009} |
| `chromeRendererPssKb` | {'int': 5009} |
| `chromeRenderers` | {'int': 5009} |
| `chromeTabs` | {'int': 5009} |
| `chromeTabsProbedProfiles` | {'int': 5009} |
| `chromeUtilityPssKb` | {'int': 5009} |
| `desktopPssKb` | {'int': 5009} |
| `hostPssKb` | {'int': 5009} |
| `initMode` | {'str': 5009} |
| `kind` | {'str': 5009} |
| `memAvailableKb` | {'int': 5009} |
| `memTotalKb` | {'int': 5009} |
| `memoryTuning` | {'bool': 5009} |
| `otherPssKb` | {'int': 5009} |
| `processes` | {'int': 5009} |
| `pssFallbackProcesses` | {'int': 5009} |
| `pssShmemKb` | {'int': 5009} |
| `shmemKb` | {'int': 5009} |
| `systemdProcesses` | {'int': 5009} |
| `systemdPssKb` | {'int': 5009} |
| `tmpfsDevShmKb` | {'int': 5009} |
| `tmpfsOtherKb` | {'int': 5009} |
| `tmpfsRunKb` | {'int': 5009} |
| `tmpfsRunUserKb` | {'int': 5009} |
| `tmpfsTailnetKb` | {'int': 5009} |
| `tmpfsTotalUsedKb` | {'int': 5009} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5009} |
| `boundedLogPssKb` | {'int': 5009} |
| `boxNodeOtherPssKb` | {'int': 5009} |
| `boxSystemPssKb` | {'int': 5009} |
| `cookiePersistPssKb` | {'int': 5009} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5009} |
| `desktopOtherPssKb` | {'int': 5009} |
| `egressTunnelPssKb` | {'int': 5009} |
| `execDaemonPrimaryPssKb` | {'int': 5009} |
| `execDaemonWindowProcesses` | {'int': 5009} |
| `execDaemonWindowPssKb` | {'int': 5009} |
| `exitWatchPssKb` | {'int': 5009} |
| `kind` | {'str': 5009} |
| `memoryTuning` | {'bool': 5009} |
| `memoryWatchPssKb` | {'int': 5009} |
| `picomPssKb` | {'int': 5009} |
| `playwrightServerPssKb` | {'int': 5009} |
| `playwrightWorkerPssKb` | {'int': 5009} |
| `sandHostPssKb` | {'int': 5009} |
| `sessionSyncPssKb` | {'int': 5009} |
| `storeFusePssKb` | {'int': 5009} |
| `supervisorPssKb` | {'int': 5009} |
| `systemdJournaldPssKb` | {'int': 5009} |
| `systemdOtherPssKb` | {'int': 5009} |
| `trustAnchorsPssKb` | {'int': 5009} |
| `uaGovernorPssKb` | {'int': 5009} |
| `unrecognizedNodeProcesses` | {'int': 5009} |
| `unrecognizedNodePssKb` | {'int': 5009} |
| `unrecognizedOtherPssKb` | {'int': 5009} |
| `webBotAuthPssKb` | {'int': 5009} |
| `websockifyPssKb` | {'int': 5009} |
| `windowRouterPssKb` | {'int': 5009} |
| `x11vncPssKb` | {'int': 5009} |
| `xfcePanelPssKb` | {'int': 5009} |
| `xfwm4PssKb` | {'int': 5009} |
| `xvfbPssKb` | {'int': 5009} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1065} |
| `kind` | {'str': 1065} |
| `source` | {'str': 1065} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5009 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
