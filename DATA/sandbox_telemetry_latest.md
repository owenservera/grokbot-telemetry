# sandbox_telemetry_parse — 2027-01-02 12:52:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7763986 lines=11093
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5008 |
| `process_role_sample` | 5008 |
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
| `chromeBrowserPssKb` | {'int': 5008} |
| `chromeGpuPssKb` | {'int': 5008} |
| `chromeOtherPssKb` | {'int': 5008} |
| `chromeProcesses` | {'int': 5008} |
| `chromeProfiles` | {'int': 5008} |
| `chromeRendererMaxPssKb` | {'int': 5008} |
| `chromeRendererPssKb` | {'int': 5008} |
| `chromeRenderers` | {'int': 5008} |
| `chromeTabs` | {'int': 5008} |
| `chromeTabsProbedProfiles` | {'int': 5008} |
| `chromeUtilityPssKb` | {'int': 5008} |
| `desktopPssKb` | {'int': 5008} |
| `hostPssKb` | {'int': 5008} |
| `initMode` | {'str': 5008} |
| `kind` | {'str': 5008} |
| `memAvailableKb` | {'int': 5008} |
| `memTotalKb` | {'int': 5008} |
| `memoryTuning` | {'bool': 5008} |
| `otherPssKb` | {'int': 5008} |
| `processes` | {'int': 5008} |
| `pssFallbackProcesses` | {'int': 5008} |
| `pssShmemKb` | {'int': 5008} |
| `shmemKb` | {'int': 5008} |
| `systemdProcesses` | {'int': 5008} |
| `systemdPssKb` | {'int': 5008} |
| `tmpfsDevShmKb` | {'int': 5008} |
| `tmpfsOtherKb` | {'int': 5008} |
| `tmpfsRunKb` | {'int': 5008} |
| `tmpfsRunUserKb` | {'int': 5008} |
| `tmpfsTailnetKb` | {'int': 5008} |
| `tmpfsTotalUsedKb` | {'int': 5008} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5008} |
| `boundedLogPssKb` | {'int': 5008} |
| `boxNodeOtherPssKb` | {'int': 5008} |
| `boxSystemPssKb` | {'int': 5008} |
| `cookiePersistPssKb` | {'int': 5008} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5008} |
| `desktopOtherPssKb` | {'int': 5008} |
| `egressTunnelPssKb` | {'int': 5008} |
| `execDaemonPrimaryPssKb` | {'int': 5008} |
| `execDaemonWindowProcesses` | {'int': 5008} |
| `execDaemonWindowPssKb` | {'int': 5008} |
| `exitWatchPssKb` | {'int': 5008} |
| `kind` | {'str': 5008} |
| `memoryTuning` | {'bool': 5008} |
| `memoryWatchPssKb` | {'int': 5008} |
| `picomPssKb` | {'int': 5008} |
| `playwrightServerPssKb` | {'int': 5008} |
| `playwrightWorkerPssKb` | {'int': 5008} |
| `sandHostPssKb` | {'int': 5008} |
| `sessionSyncPssKb` | {'int': 5008} |
| `storeFusePssKb` | {'int': 5008} |
| `supervisorPssKb` | {'int': 5008} |
| `systemdJournaldPssKb` | {'int': 5008} |
| `systemdOtherPssKb` | {'int': 5008} |
| `trustAnchorsPssKb` | {'int': 5008} |
| `uaGovernorPssKb` | {'int': 5008} |
| `unrecognizedNodeProcesses` | {'int': 5008} |
| `unrecognizedNodePssKb` | {'int': 5008} |
| `unrecognizedOtherPssKb` | {'int': 5008} |
| `webBotAuthPssKb` | {'int': 5008} |
| `websockifyPssKb` | {'int': 5008} |
| `windowRouterPssKb` | {'int': 5008} |
| `x11vncPssKb` | {'int': 5008} |
| `xfcePanelPssKb` | {'int': 5008} |
| `xfwm4PssKb` | {'int': 5008} |
| `xvfbPssKb` | {'int': 5008} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1065} |
| `kind` | {'str': 1065} |
| `source` | {'str': 1065} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5008 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
