# sandbox_telemetry_parse — 2027-01-02 10:56:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7642736 lines=10916
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4930 |
| `process_role_sample` | 4930 |
| `store_fuse_start` | 1044 |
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
| `chromeBrowserPssKb` | {'int': 4930} |
| `chromeGpuPssKb` | {'int': 4930} |
| `chromeOtherPssKb` | {'int': 4930} |
| `chromeProcesses` | {'int': 4930} |
| `chromeProfiles` | {'int': 4930} |
| `chromeRendererMaxPssKb` | {'int': 4930} |
| `chromeRendererPssKb` | {'int': 4930} |
| `chromeRenderers` | {'int': 4930} |
| `chromeTabs` | {'int': 4930} |
| `chromeTabsProbedProfiles` | {'int': 4930} |
| `chromeUtilityPssKb` | {'int': 4930} |
| `desktopPssKb` | {'int': 4930} |
| `hostPssKb` | {'int': 4930} |
| `initMode` | {'str': 4930} |
| `kind` | {'str': 4930} |
| `memAvailableKb` | {'int': 4930} |
| `memTotalKb` | {'int': 4930} |
| `memoryTuning` | {'bool': 4930} |
| `otherPssKb` | {'int': 4930} |
| `processes` | {'int': 4930} |
| `pssFallbackProcesses` | {'int': 4930} |
| `pssShmemKb` | {'int': 4930} |
| `shmemKb` | {'int': 4930} |
| `systemdProcesses` | {'int': 4930} |
| `systemdPssKb` | {'int': 4930} |
| `tmpfsDevShmKb` | {'int': 4930} |
| `tmpfsOtherKb` | {'int': 4930} |
| `tmpfsRunKb` | {'int': 4930} |
| `tmpfsRunUserKb` | {'int': 4930} |
| `tmpfsTailnetKb` | {'int': 4930} |
| `tmpfsTotalUsedKb` | {'int': 4930} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4930} |
| `boundedLogPssKb` | {'int': 4930} |
| `boxNodeOtherPssKb` | {'int': 4930} |
| `boxSystemPssKb` | {'int': 4930} |
| `cookiePersistPssKb` | {'int': 4930} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4930} |
| `desktopOtherPssKb` | {'int': 4930} |
| `egressTunnelPssKb` | {'int': 4930} |
| `execDaemonPrimaryPssKb` | {'int': 4930} |
| `execDaemonWindowProcesses` | {'int': 4930} |
| `execDaemonWindowPssKb` | {'int': 4930} |
| `exitWatchPssKb` | {'int': 4930} |
| `kind` | {'str': 4930} |
| `memoryTuning` | {'bool': 4930} |
| `memoryWatchPssKb` | {'int': 4930} |
| `picomPssKb` | {'int': 4930} |
| `playwrightServerPssKb` | {'int': 4930} |
| `playwrightWorkerPssKb` | {'int': 4930} |
| `sandHostPssKb` | {'int': 4930} |
| `sessionSyncPssKb` | {'int': 4930} |
| `storeFusePssKb` | {'int': 4930} |
| `supervisorPssKb` | {'int': 4930} |
| `systemdJournaldPssKb` | {'int': 4930} |
| `systemdOtherPssKb` | {'int': 4930} |
| `trustAnchorsPssKb` | {'int': 4930} |
| `uaGovernorPssKb` | {'int': 4930} |
| `unrecognizedNodeProcesses` | {'int': 4930} |
| `unrecognizedNodePssKb` | {'int': 4930} |
| `unrecognizedOtherPssKb` | {'int': 4930} |
| `webBotAuthPssKb` | {'int': 4930} |
| `websockifyPssKb` | {'int': 4930} |
| `windowRouterPssKb` | {'int': 4930} |
| `x11vncPssKb` | {'int': 4930} |
| `xfcePanelPssKb` | {'int': 4930} |
| `xfwm4PssKb` | {'int': 4930} |
| `xvfbPssKb` | {'int': 4930} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1044} |
| `kind` | {'str': 1044} |
| `source` | {'str': 1044} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4930 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
