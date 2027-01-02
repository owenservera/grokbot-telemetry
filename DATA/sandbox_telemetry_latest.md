# sandbox_telemetry_parse — 2027-01-02 05:50:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7298889 lines=10429
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4708 |
| `process_role_sample` | 4708 |
| `store_fuse_start` | 1001 |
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
| `chromeBrowserPssKb` | {'int': 4708} |
| `chromeGpuPssKb` | {'int': 4708} |
| `chromeOtherPssKb` | {'int': 4708} |
| `chromeProcesses` | {'int': 4708} |
| `chromeProfiles` | {'int': 4708} |
| `chromeRendererMaxPssKb` | {'int': 4708} |
| `chromeRendererPssKb` | {'int': 4708} |
| `chromeRenderers` | {'int': 4708} |
| `chromeTabs` | {'int': 4708} |
| `chromeTabsProbedProfiles` | {'int': 4708} |
| `chromeUtilityPssKb` | {'int': 4708} |
| `desktopPssKb` | {'int': 4708} |
| `hostPssKb` | {'int': 4708} |
| `initMode` | {'str': 4708} |
| `kind` | {'str': 4708} |
| `memAvailableKb` | {'int': 4708} |
| `memTotalKb` | {'int': 4708} |
| `memoryTuning` | {'bool': 4708} |
| `otherPssKb` | {'int': 4708} |
| `processes` | {'int': 4708} |
| `pssFallbackProcesses` | {'int': 4708} |
| `pssShmemKb` | {'int': 4708} |
| `shmemKb` | {'int': 4708} |
| `systemdProcesses` | {'int': 4708} |
| `systemdPssKb` | {'int': 4708} |
| `tmpfsDevShmKb` | {'int': 4708} |
| `tmpfsOtherKb` | {'int': 4708} |
| `tmpfsRunKb` | {'int': 4708} |
| `tmpfsRunUserKb` | {'int': 4708} |
| `tmpfsTailnetKb` | {'int': 4708} |
| `tmpfsTotalUsedKb` | {'int': 4708} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4708} |
| `boundedLogPssKb` | {'int': 4708} |
| `boxNodeOtherPssKb` | {'int': 4708} |
| `boxSystemPssKb` | {'int': 4708} |
| `cookiePersistPssKb` | {'int': 4708} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4708} |
| `desktopOtherPssKb` | {'int': 4708} |
| `egressTunnelPssKb` | {'int': 4708} |
| `execDaemonPrimaryPssKb` | {'int': 4708} |
| `execDaemonWindowProcesses` | {'int': 4708} |
| `execDaemonWindowPssKb` | {'int': 4708} |
| `exitWatchPssKb` | {'int': 4708} |
| `kind` | {'str': 4708} |
| `memoryTuning` | {'bool': 4708} |
| `memoryWatchPssKb` | {'int': 4708} |
| `picomPssKb` | {'int': 4708} |
| `playwrightServerPssKb` | {'int': 4708} |
| `playwrightWorkerPssKb` | {'int': 4708} |
| `sandHostPssKb` | {'int': 4708} |
| `sessionSyncPssKb` | {'int': 4708} |
| `storeFusePssKb` | {'int': 4708} |
| `supervisorPssKb` | {'int': 4708} |
| `systemdJournaldPssKb` | {'int': 4708} |
| `systemdOtherPssKb` | {'int': 4708} |
| `trustAnchorsPssKb` | {'int': 4708} |
| `uaGovernorPssKb` | {'int': 4708} |
| `unrecognizedNodeProcesses` | {'int': 4708} |
| `unrecognizedNodePssKb` | {'int': 4708} |
| `unrecognizedOtherPssKb` | {'int': 4708} |
| `webBotAuthPssKb` | {'int': 4708} |
| `websockifyPssKb` | {'int': 4708} |
| `windowRouterPssKb` | {'int': 4708} |
| `x11vncPssKb` | {'int': 4708} |
| `xfcePanelPssKb` | {'int': 4708} |
| `xfwm4PssKb` | {'int': 4708} |
| `xvfbPssKb` | {'int': 4708} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1001} |
| `kind` | {'str': 1001} |
| `source` | {'str': 1001} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4708 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
