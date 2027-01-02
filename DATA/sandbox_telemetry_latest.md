# sandbox_telemetry_parse — 2027-01-02 09:38:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7549836 lines=10785
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4870 |
| `process_role_sample` | 4870 |
| `store_fuse_start` | 1033 |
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
| `chromeBrowserPssKb` | {'int': 4870} |
| `chromeGpuPssKb` | {'int': 4870} |
| `chromeOtherPssKb` | {'int': 4870} |
| `chromeProcesses` | {'int': 4870} |
| `chromeProfiles` | {'int': 4870} |
| `chromeRendererMaxPssKb` | {'int': 4870} |
| `chromeRendererPssKb` | {'int': 4870} |
| `chromeRenderers` | {'int': 4870} |
| `chromeTabs` | {'int': 4870} |
| `chromeTabsProbedProfiles` | {'int': 4870} |
| `chromeUtilityPssKb` | {'int': 4870} |
| `desktopPssKb` | {'int': 4870} |
| `hostPssKb` | {'int': 4870} |
| `initMode` | {'str': 4870} |
| `kind` | {'str': 4870} |
| `memAvailableKb` | {'int': 4870} |
| `memTotalKb` | {'int': 4870} |
| `memoryTuning` | {'bool': 4870} |
| `otherPssKb` | {'int': 4870} |
| `processes` | {'int': 4870} |
| `pssFallbackProcesses` | {'int': 4870} |
| `pssShmemKb` | {'int': 4870} |
| `shmemKb` | {'int': 4870} |
| `systemdProcesses` | {'int': 4870} |
| `systemdPssKb` | {'int': 4870} |
| `tmpfsDevShmKb` | {'int': 4870} |
| `tmpfsOtherKb` | {'int': 4870} |
| `tmpfsRunKb` | {'int': 4870} |
| `tmpfsRunUserKb` | {'int': 4870} |
| `tmpfsTailnetKb` | {'int': 4870} |
| `tmpfsTotalUsedKb` | {'int': 4870} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4870} |
| `boundedLogPssKb` | {'int': 4870} |
| `boxNodeOtherPssKb` | {'int': 4870} |
| `boxSystemPssKb` | {'int': 4870} |
| `cookiePersistPssKb` | {'int': 4870} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4870} |
| `desktopOtherPssKb` | {'int': 4870} |
| `egressTunnelPssKb` | {'int': 4870} |
| `execDaemonPrimaryPssKb` | {'int': 4870} |
| `execDaemonWindowProcesses` | {'int': 4870} |
| `execDaemonWindowPssKb` | {'int': 4870} |
| `exitWatchPssKb` | {'int': 4870} |
| `kind` | {'str': 4870} |
| `memoryTuning` | {'bool': 4870} |
| `memoryWatchPssKb` | {'int': 4870} |
| `picomPssKb` | {'int': 4870} |
| `playwrightServerPssKb` | {'int': 4870} |
| `playwrightWorkerPssKb` | {'int': 4870} |
| `sandHostPssKb` | {'int': 4870} |
| `sessionSyncPssKb` | {'int': 4870} |
| `storeFusePssKb` | {'int': 4870} |
| `supervisorPssKb` | {'int': 4870} |
| `systemdJournaldPssKb` | {'int': 4870} |
| `systemdOtherPssKb` | {'int': 4870} |
| `trustAnchorsPssKb` | {'int': 4870} |
| `uaGovernorPssKb` | {'int': 4870} |
| `unrecognizedNodeProcesses` | {'int': 4870} |
| `unrecognizedNodePssKb` | {'int': 4870} |
| `unrecognizedOtherPssKb` | {'int': 4870} |
| `webBotAuthPssKb` | {'int': 4870} |
| `websockifyPssKb` | {'int': 4870} |
| `windowRouterPssKb` | {'int': 4870} |
| `x11vncPssKb` | {'int': 4870} |
| `xfcePanelPssKb` | {'int': 4870} |
| `xfwm4PssKb` | {'int': 4870} |
| `xvfbPssKb` | {'int': 4870} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1033} |
| `kind` | {'str': 1033} |
| `source` | {'str': 1033} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4870 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
