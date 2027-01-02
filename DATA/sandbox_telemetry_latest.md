# sandbox_telemetry_parse — 2027-01-02 02:58:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7118930 lines=10171
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4592 |
| `process_role_sample` | 4592 |
| `store_fuse_start` | 975 |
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
| `chromeBrowserPssKb` | {'int': 4592} |
| `chromeGpuPssKb` | {'int': 4592} |
| `chromeOtherPssKb` | {'int': 4592} |
| `chromeProcesses` | {'int': 4592} |
| `chromeProfiles` | {'int': 4592} |
| `chromeRendererMaxPssKb` | {'int': 4592} |
| `chromeRendererPssKb` | {'int': 4592} |
| `chromeRenderers` | {'int': 4592} |
| `chromeTabs` | {'int': 4592} |
| `chromeTabsProbedProfiles` | {'int': 4592} |
| `chromeUtilityPssKb` | {'int': 4592} |
| `desktopPssKb` | {'int': 4592} |
| `hostPssKb` | {'int': 4592} |
| `initMode` | {'str': 4592} |
| `kind` | {'str': 4592} |
| `memAvailableKb` | {'int': 4592} |
| `memTotalKb` | {'int': 4592} |
| `memoryTuning` | {'bool': 4592} |
| `otherPssKb` | {'int': 4592} |
| `processes` | {'int': 4592} |
| `pssFallbackProcesses` | {'int': 4592} |
| `pssShmemKb` | {'int': 4592} |
| `shmemKb` | {'int': 4592} |
| `systemdProcesses` | {'int': 4592} |
| `systemdPssKb` | {'int': 4592} |
| `tmpfsDevShmKb` | {'int': 4592} |
| `tmpfsOtherKb` | {'int': 4592} |
| `tmpfsRunKb` | {'int': 4592} |
| `tmpfsRunUserKb` | {'int': 4592} |
| `tmpfsTailnetKb` | {'int': 4592} |
| `tmpfsTotalUsedKb` | {'int': 4592} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4592} |
| `boundedLogPssKb` | {'int': 4592} |
| `boxNodeOtherPssKb` | {'int': 4592} |
| `boxSystemPssKb` | {'int': 4592} |
| `cookiePersistPssKb` | {'int': 4592} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4592} |
| `desktopOtherPssKb` | {'int': 4592} |
| `egressTunnelPssKb` | {'int': 4592} |
| `execDaemonPrimaryPssKb` | {'int': 4592} |
| `execDaemonWindowProcesses` | {'int': 4592} |
| `execDaemonWindowPssKb` | {'int': 4592} |
| `exitWatchPssKb` | {'int': 4592} |
| `kind` | {'str': 4592} |
| `memoryTuning` | {'bool': 4592} |
| `memoryWatchPssKb` | {'int': 4592} |
| `picomPssKb` | {'int': 4592} |
| `playwrightServerPssKb` | {'int': 4592} |
| `playwrightWorkerPssKb` | {'int': 4592} |
| `sandHostPssKb` | {'int': 4592} |
| `sessionSyncPssKb` | {'int': 4592} |
| `storeFusePssKb` | {'int': 4592} |
| `supervisorPssKb` | {'int': 4592} |
| `systemdJournaldPssKb` | {'int': 4592} |
| `systemdOtherPssKb` | {'int': 4592} |
| `trustAnchorsPssKb` | {'int': 4592} |
| `uaGovernorPssKb` | {'int': 4592} |
| `unrecognizedNodeProcesses` | {'int': 4592} |
| `unrecognizedNodePssKb` | {'int': 4592} |
| `unrecognizedOtherPssKb` | {'int': 4592} |
| `webBotAuthPssKb` | {'int': 4592} |
| `websockifyPssKb` | {'int': 4592} |
| `windowRouterPssKb` | {'int': 4592} |
| `x11vncPssKb` | {'int': 4592} |
| `xfcePanelPssKb` | {'int': 4592} |
| `xfwm4PssKb` | {'int': 4592} |
| `xvfbPssKb` | {'int': 4592} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 975} |
| `kind` | {'str': 975} |
| `source` | {'str': 975} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4592 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
