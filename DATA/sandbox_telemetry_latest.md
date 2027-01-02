# sandbox_telemetry_parse — 2027-01-02 07:10:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7385798 lines=10554
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4764 |
| `process_role_sample` | 4764 |
| `store_fuse_start` | 1014 |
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
| `chromeBrowserPssKb` | {'int': 4764} |
| `chromeGpuPssKb` | {'int': 4764} |
| `chromeOtherPssKb` | {'int': 4764} |
| `chromeProcesses` | {'int': 4764} |
| `chromeProfiles` | {'int': 4764} |
| `chromeRendererMaxPssKb` | {'int': 4764} |
| `chromeRendererPssKb` | {'int': 4764} |
| `chromeRenderers` | {'int': 4764} |
| `chromeTabs` | {'int': 4764} |
| `chromeTabsProbedProfiles` | {'int': 4764} |
| `chromeUtilityPssKb` | {'int': 4764} |
| `desktopPssKb` | {'int': 4764} |
| `hostPssKb` | {'int': 4764} |
| `initMode` | {'str': 4764} |
| `kind` | {'str': 4764} |
| `memAvailableKb` | {'int': 4764} |
| `memTotalKb` | {'int': 4764} |
| `memoryTuning` | {'bool': 4764} |
| `otherPssKb` | {'int': 4764} |
| `processes` | {'int': 4764} |
| `pssFallbackProcesses` | {'int': 4764} |
| `pssShmemKb` | {'int': 4764} |
| `shmemKb` | {'int': 4764} |
| `systemdProcesses` | {'int': 4764} |
| `systemdPssKb` | {'int': 4764} |
| `tmpfsDevShmKb` | {'int': 4764} |
| `tmpfsOtherKb` | {'int': 4764} |
| `tmpfsRunKb` | {'int': 4764} |
| `tmpfsRunUserKb` | {'int': 4764} |
| `tmpfsTailnetKb` | {'int': 4764} |
| `tmpfsTotalUsedKb` | {'int': 4764} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4764} |
| `boundedLogPssKb` | {'int': 4764} |
| `boxNodeOtherPssKb` | {'int': 4764} |
| `boxSystemPssKb` | {'int': 4764} |
| `cookiePersistPssKb` | {'int': 4764} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4764} |
| `desktopOtherPssKb` | {'int': 4764} |
| `egressTunnelPssKb` | {'int': 4764} |
| `execDaemonPrimaryPssKb` | {'int': 4764} |
| `execDaemonWindowProcesses` | {'int': 4764} |
| `execDaemonWindowPssKb` | {'int': 4764} |
| `exitWatchPssKb` | {'int': 4764} |
| `kind` | {'str': 4764} |
| `memoryTuning` | {'bool': 4764} |
| `memoryWatchPssKb` | {'int': 4764} |
| `picomPssKb` | {'int': 4764} |
| `playwrightServerPssKb` | {'int': 4764} |
| `playwrightWorkerPssKb` | {'int': 4764} |
| `sandHostPssKb` | {'int': 4764} |
| `sessionSyncPssKb` | {'int': 4764} |
| `storeFusePssKb` | {'int': 4764} |
| `supervisorPssKb` | {'int': 4764} |
| `systemdJournaldPssKb` | {'int': 4764} |
| `systemdOtherPssKb` | {'int': 4764} |
| `trustAnchorsPssKb` | {'int': 4764} |
| `uaGovernorPssKb` | {'int': 4764} |
| `unrecognizedNodeProcesses` | {'int': 4764} |
| `unrecognizedNodePssKb` | {'int': 4764} |
| `unrecognizedOtherPssKb` | {'int': 4764} |
| `webBotAuthPssKb` | {'int': 4764} |
| `websockifyPssKb` | {'int': 4764} |
| `windowRouterPssKb` | {'int': 4764} |
| `x11vncPssKb` | {'int': 4764} |
| `xfcePanelPssKb` | {'int': 4764} |
| `xfwm4PssKb` | {'int': 4764} |
| `xvfbPssKb` | {'int': 4764} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1014} |
| `kind` | {'str': 1014} |
| `source` | {'str': 1014} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4764 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
