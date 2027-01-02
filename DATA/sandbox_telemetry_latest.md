# sandbox_telemetry_parse — 2027-01-02 08:04:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7441645 lines=10634
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4800 |
| `process_role_sample` | 4800 |
| `store_fuse_start` | 1022 |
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
| `chromeBrowserPssKb` | {'int': 4800} |
| `chromeGpuPssKb` | {'int': 4800} |
| `chromeOtherPssKb` | {'int': 4800} |
| `chromeProcesses` | {'int': 4800} |
| `chromeProfiles` | {'int': 4800} |
| `chromeRendererMaxPssKb` | {'int': 4800} |
| `chromeRendererPssKb` | {'int': 4800} |
| `chromeRenderers` | {'int': 4800} |
| `chromeTabs` | {'int': 4800} |
| `chromeTabsProbedProfiles` | {'int': 4800} |
| `chromeUtilityPssKb` | {'int': 4800} |
| `desktopPssKb` | {'int': 4800} |
| `hostPssKb` | {'int': 4800} |
| `initMode` | {'str': 4800} |
| `kind` | {'str': 4800} |
| `memAvailableKb` | {'int': 4800} |
| `memTotalKb` | {'int': 4800} |
| `memoryTuning` | {'bool': 4800} |
| `otherPssKb` | {'int': 4800} |
| `processes` | {'int': 4800} |
| `pssFallbackProcesses` | {'int': 4800} |
| `pssShmemKb` | {'int': 4800} |
| `shmemKb` | {'int': 4800} |
| `systemdProcesses` | {'int': 4800} |
| `systemdPssKb` | {'int': 4800} |
| `tmpfsDevShmKb` | {'int': 4800} |
| `tmpfsOtherKb` | {'int': 4800} |
| `tmpfsRunKb` | {'int': 4800} |
| `tmpfsRunUserKb` | {'int': 4800} |
| `tmpfsTailnetKb` | {'int': 4800} |
| `tmpfsTotalUsedKb` | {'int': 4800} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4800} |
| `boundedLogPssKb` | {'int': 4800} |
| `boxNodeOtherPssKb` | {'int': 4800} |
| `boxSystemPssKb` | {'int': 4800} |
| `cookiePersistPssKb` | {'int': 4800} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4800} |
| `desktopOtherPssKb` | {'int': 4800} |
| `egressTunnelPssKb` | {'int': 4800} |
| `execDaemonPrimaryPssKb` | {'int': 4800} |
| `execDaemonWindowProcesses` | {'int': 4800} |
| `execDaemonWindowPssKb` | {'int': 4800} |
| `exitWatchPssKb` | {'int': 4800} |
| `kind` | {'str': 4800} |
| `memoryTuning` | {'bool': 4800} |
| `memoryWatchPssKb` | {'int': 4800} |
| `picomPssKb` | {'int': 4800} |
| `playwrightServerPssKb` | {'int': 4800} |
| `playwrightWorkerPssKb` | {'int': 4800} |
| `sandHostPssKb` | {'int': 4800} |
| `sessionSyncPssKb` | {'int': 4800} |
| `storeFusePssKb` | {'int': 4800} |
| `supervisorPssKb` | {'int': 4800} |
| `systemdJournaldPssKb` | {'int': 4800} |
| `systemdOtherPssKb` | {'int': 4800} |
| `trustAnchorsPssKb` | {'int': 4800} |
| `uaGovernorPssKb` | {'int': 4800} |
| `unrecognizedNodeProcesses` | {'int': 4800} |
| `unrecognizedNodePssKb` | {'int': 4800} |
| `unrecognizedOtherPssKb` | {'int': 4800} |
| `webBotAuthPssKb` | {'int': 4800} |
| `websockifyPssKb` | {'int': 4800} |
| `windowRouterPssKb` | {'int': 4800} |
| `x11vncPssKb` | {'int': 4800} |
| `xfcePanelPssKb` | {'int': 4800} |
| `xfwm4PssKb` | {'int': 4800} |
| `xvfbPssKb` | {'int': 4800} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1022} |
| `kind` | {'str': 1022} |
| `source` | {'str': 1022} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4800 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
