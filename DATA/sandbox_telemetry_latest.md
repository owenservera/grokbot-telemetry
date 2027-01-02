# sandbox_telemetry_parse — 2027-01-02 09:16:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7526503 lines=10751
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4855 |
| `process_role_sample` | 4855 |
| `store_fuse_start` | 1029 |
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
| `chromeBrowserPssKb` | {'int': 4855} |
| `chromeGpuPssKb` | {'int': 4855} |
| `chromeOtherPssKb` | {'int': 4855} |
| `chromeProcesses` | {'int': 4855} |
| `chromeProfiles` | {'int': 4855} |
| `chromeRendererMaxPssKb` | {'int': 4855} |
| `chromeRendererPssKb` | {'int': 4855} |
| `chromeRenderers` | {'int': 4855} |
| `chromeTabs` | {'int': 4855} |
| `chromeTabsProbedProfiles` | {'int': 4855} |
| `chromeUtilityPssKb` | {'int': 4855} |
| `desktopPssKb` | {'int': 4855} |
| `hostPssKb` | {'int': 4855} |
| `initMode` | {'str': 4855} |
| `kind` | {'str': 4855} |
| `memAvailableKb` | {'int': 4855} |
| `memTotalKb` | {'int': 4855} |
| `memoryTuning` | {'bool': 4855} |
| `otherPssKb` | {'int': 4855} |
| `processes` | {'int': 4855} |
| `pssFallbackProcesses` | {'int': 4855} |
| `pssShmemKb` | {'int': 4855} |
| `shmemKb` | {'int': 4855} |
| `systemdProcesses` | {'int': 4855} |
| `systemdPssKb` | {'int': 4855} |
| `tmpfsDevShmKb` | {'int': 4855} |
| `tmpfsOtherKb` | {'int': 4855} |
| `tmpfsRunKb` | {'int': 4855} |
| `tmpfsRunUserKb` | {'int': 4855} |
| `tmpfsTailnetKb` | {'int': 4855} |
| `tmpfsTotalUsedKb` | {'int': 4855} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4855} |
| `boundedLogPssKb` | {'int': 4855} |
| `boxNodeOtherPssKb` | {'int': 4855} |
| `boxSystemPssKb` | {'int': 4855} |
| `cookiePersistPssKb` | {'int': 4855} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4855} |
| `desktopOtherPssKb` | {'int': 4855} |
| `egressTunnelPssKb` | {'int': 4855} |
| `execDaemonPrimaryPssKb` | {'int': 4855} |
| `execDaemonWindowProcesses` | {'int': 4855} |
| `execDaemonWindowPssKb` | {'int': 4855} |
| `exitWatchPssKb` | {'int': 4855} |
| `kind` | {'str': 4855} |
| `memoryTuning` | {'bool': 4855} |
| `memoryWatchPssKb` | {'int': 4855} |
| `picomPssKb` | {'int': 4855} |
| `playwrightServerPssKb` | {'int': 4855} |
| `playwrightWorkerPssKb` | {'int': 4855} |
| `sandHostPssKb` | {'int': 4855} |
| `sessionSyncPssKb` | {'int': 4855} |
| `storeFusePssKb` | {'int': 4855} |
| `supervisorPssKb` | {'int': 4855} |
| `systemdJournaldPssKb` | {'int': 4855} |
| `systemdOtherPssKb` | {'int': 4855} |
| `trustAnchorsPssKb` | {'int': 4855} |
| `uaGovernorPssKb` | {'int': 4855} |
| `unrecognizedNodeProcesses` | {'int': 4855} |
| `unrecognizedNodePssKb` | {'int': 4855} |
| `unrecognizedOtherPssKb` | {'int': 4855} |
| `webBotAuthPssKb` | {'int': 4855} |
| `websockifyPssKb` | {'int': 4855} |
| `windowRouterPssKb` | {'int': 4855} |
| `x11vncPssKb` | {'int': 4855} |
| `xfcePanelPssKb` | {'int': 4855} |
| `xfwm4PssKb` | {'int': 4855} |
| `xvfbPssKb` | {'int': 4855} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1029} |
| `kind` | {'str': 1029} |
| `source` | {'str': 1029} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4855 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
