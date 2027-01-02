# sandbox_telemetry_parse — 2027-01-02 02:00:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7050681 lines=10073
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4548 |
| `process_role_sample` | 4548 |
| `store_fuse_start` | 965 |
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
| `chromeBrowserPssKb` | {'int': 4548} |
| `chromeGpuPssKb` | {'int': 4548} |
| `chromeOtherPssKb` | {'int': 4548} |
| `chromeProcesses` | {'int': 4548} |
| `chromeProfiles` | {'int': 4548} |
| `chromeRendererMaxPssKb` | {'int': 4548} |
| `chromeRendererPssKb` | {'int': 4548} |
| `chromeRenderers` | {'int': 4548} |
| `chromeTabs` | {'int': 4548} |
| `chromeTabsProbedProfiles` | {'int': 4548} |
| `chromeUtilityPssKb` | {'int': 4548} |
| `desktopPssKb` | {'int': 4548} |
| `hostPssKb` | {'int': 4548} |
| `initMode` | {'str': 4548} |
| `kind` | {'str': 4548} |
| `memAvailableKb` | {'int': 4548} |
| `memTotalKb` | {'int': 4548} |
| `memoryTuning` | {'bool': 4548} |
| `otherPssKb` | {'int': 4548} |
| `processes` | {'int': 4548} |
| `pssFallbackProcesses` | {'int': 4548} |
| `pssShmemKb` | {'int': 4548} |
| `shmemKb` | {'int': 4548} |
| `systemdProcesses` | {'int': 4548} |
| `systemdPssKb` | {'int': 4548} |
| `tmpfsDevShmKb` | {'int': 4548} |
| `tmpfsOtherKb` | {'int': 4548} |
| `tmpfsRunKb` | {'int': 4548} |
| `tmpfsRunUserKb` | {'int': 4548} |
| `tmpfsTailnetKb` | {'int': 4548} |
| `tmpfsTotalUsedKb` | {'int': 4548} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4548} |
| `boundedLogPssKb` | {'int': 4548} |
| `boxNodeOtherPssKb` | {'int': 4548} |
| `boxSystemPssKb` | {'int': 4548} |
| `cookiePersistPssKb` | {'int': 4548} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4548} |
| `desktopOtherPssKb` | {'int': 4548} |
| `egressTunnelPssKb` | {'int': 4548} |
| `execDaemonPrimaryPssKb` | {'int': 4548} |
| `execDaemonWindowProcesses` | {'int': 4548} |
| `execDaemonWindowPssKb` | {'int': 4548} |
| `exitWatchPssKb` | {'int': 4548} |
| `kind` | {'str': 4548} |
| `memoryTuning` | {'bool': 4548} |
| `memoryWatchPssKb` | {'int': 4548} |
| `picomPssKb` | {'int': 4548} |
| `playwrightServerPssKb` | {'int': 4548} |
| `playwrightWorkerPssKb` | {'int': 4548} |
| `sandHostPssKb` | {'int': 4548} |
| `sessionSyncPssKb` | {'int': 4548} |
| `storeFusePssKb` | {'int': 4548} |
| `supervisorPssKb` | {'int': 4548} |
| `systemdJournaldPssKb` | {'int': 4548} |
| `systemdOtherPssKb` | {'int': 4548} |
| `trustAnchorsPssKb` | {'int': 4548} |
| `uaGovernorPssKb` | {'int': 4548} |
| `unrecognizedNodeProcesses` | {'int': 4548} |
| `unrecognizedNodePssKb` | {'int': 4548} |
| `unrecognizedOtherPssKb` | {'int': 4548} |
| `webBotAuthPssKb` | {'int': 4548} |
| `websockifyPssKb` | {'int': 4548} |
| `windowRouterPssKb` | {'int': 4548} |
| `x11vncPssKb` | {'int': 4548} |
| `xfcePanelPssKb` | {'int': 4548} |
| `xfwm4PssKb` | {'int': 4548} |
| `xvfbPssKb` | {'int': 4548} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 965} |
| `kind` | {'str': 965} |
| `source` | {'str': 965} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4548 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
