# sandbox_telemetry_parse — 2027-01-02 12:58:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7768663 lines=11100
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5011 |
| `process_role_sample` | 5011 |
| `store_fuse_start` | 1066 |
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
| `chromeBrowserPssKb` | {'int': 5011} |
| `chromeGpuPssKb` | {'int': 5011} |
| `chromeOtherPssKb` | {'int': 5011} |
| `chromeProcesses` | {'int': 5011} |
| `chromeProfiles` | {'int': 5011} |
| `chromeRendererMaxPssKb` | {'int': 5011} |
| `chromeRendererPssKb` | {'int': 5011} |
| `chromeRenderers` | {'int': 5011} |
| `chromeTabs` | {'int': 5011} |
| `chromeTabsProbedProfiles` | {'int': 5011} |
| `chromeUtilityPssKb` | {'int': 5011} |
| `desktopPssKb` | {'int': 5011} |
| `hostPssKb` | {'int': 5011} |
| `initMode` | {'str': 5011} |
| `kind` | {'str': 5011} |
| `memAvailableKb` | {'int': 5011} |
| `memTotalKb` | {'int': 5011} |
| `memoryTuning` | {'bool': 5011} |
| `otherPssKb` | {'int': 5011} |
| `processes` | {'int': 5011} |
| `pssFallbackProcesses` | {'int': 5011} |
| `pssShmemKb` | {'int': 5011} |
| `shmemKb` | {'int': 5011} |
| `systemdProcesses` | {'int': 5011} |
| `systemdPssKb` | {'int': 5011} |
| `tmpfsDevShmKb` | {'int': 5011} |
| `tmpfsOtherKb` | {'int': 5011} |
| `tmpfsRunKb` | {'int': 5011} |
| `tmpfsRunUserKb` | {'int': 5011} |
| `tmpfsTailnetKb` | {'int': 5011} |
| `tmpfsTotalUsedKb` | {'int': 5011} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5011} |
| `boundedLogPssKb` | {'int': 5011} |
| `boxNodeOtherPssKb` | {'int': 5011} |
| `boxSystemPssKb` | {'int': 5011} |
| `cookiePersistPssKb` | {'int': 5011} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5011} |
| `desktopOtherPssKb` | {'int': 5011} |
| `egressTunnelPssKb` | {'int': 5011} |
| `execDaemonPrimaryPssKb` | {'int': 5011} |
| `execDaemonWindowProcesses` | {'int': 5011} |
| `execDaemonWindowPssKb` | {'int': 5011} |
| `exitWatchPssKb` | {'int': 5011} |
| `kind` | {'str': 5011} |
| `memoryTuning` | {'bool': 5011} |
| `memoryWatchPssKb` | {'int': 5011} |
| `picomPssKb` | {'int': 5011} |
| `playwrightServerPssKb` | {'int': 5011} |
| `playwrightWorkerPssKb` | {'int': 5011} |
| `sandHostPssKb` | {'int': 5011} |
| `sessionSyncPssKb` | {'int': 5011} |
| `storeFusePssKb` | {'int': 5011} |
| `supervisorPssKb` | {'int': 5011} |
| `systemdJournaldPssKb` | {'int': 5011} |
| `systemdOtherPssKb` | {'int': 5011} |
| `trustAnchorsPssKb` | {'int': 5011} |
| `uaGovernorPssKb` | {'int': 5011} |
| `unrecognizedNodeProcesses` | {'int': 5011} |
| `unrecognizedNodePssKb` | {'int': 5011} |
| `unrecognizedOtherPssKb` | {'int': 5011} |
| `webBotAuthPssKb` | {'int': 5011} |
| `websockifyPssKb` | {'int': 5011} |
| `windowRouterPssKb` | {'int': 5011} |
| `x11vncPssKb` | {'int': 5011} |
| `xfcePanelPssKb` | {'int': 5011} |
| `xfwm4PssKb` | {'int': 5011} |
| `xvfbPssKb` | {'int': 5011} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1066} |
| `kind` | {'str': 1066} |
| `source` | {'str': 1066} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5011 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
