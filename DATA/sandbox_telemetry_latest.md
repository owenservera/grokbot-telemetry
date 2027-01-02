# sandbox_telemetry_parse — 2027-01-02 10:58:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7644271 lines=10918
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4931 |
| `process_role_sample` | 4931 |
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
| `chromeBrowserPssKb` | {'int': 4931} |
| `chromeGpuPssKb` | {'int': 4931} |
| `chromeOtherPssKb` | {'int': 4931} |
| `chromeProcesses` | {'int': 4931} |
| `chromeProfiles` | {'int': 4931} |
| `chromeRendererMaxPssKb` | {'int': 4931} |
| `chromeRendererPssKb` | {'int': 4931} |
| `chromeRenderers` | {'int': 4931} |
| `chromeTabs` | {'int': 4931} |
| `chromeTabsProbedProfiles` | {'int': 4931} |
| `chromeUtilityPssKb` | {'int': 4931} |
| `desktopPssKb` | {'int': 4931} |
| `hostPssKb` | {'int': 4931} |
| `initMode` | {'str': 4931} |
| `kind` | {'str': 4931} |
| `memAvailableKb` | {'int': 4931} |
| `memTotalKb` | {'int': 4931} |
| `memoryTuning` | {'bool': 4931} |
| `otherPssKb` | {'int': 4931} |
| `processes` | {'int': 4931} |
| `pssFallbackProcesses` | {'int': 4931} |
| `pssShmemKb` | {'int': 4931} |
| `shmemKb` | {'int': 4931} |
| `systemdProcesses` | {'int': 4931} |
| `systemdPssKb` | {'int': 4931} |
| `tmpfsDevShmKb` | {'int': 4931} |
| `tmpfsOtherKb` | {'int': 4931} |
| `tmpfsRunKb` | {'int': 4931} |
| `tmpfsRunUserKb` | {'int': 4931} |
| `tmpfsTailnetKb` | {'int': 4931} |
| `tmpfsTotalUsedKb` | {'int': 4931} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4931} |
| `boundedLogPssKb` | {'int': 4931} |
| `boxNodeOtherPssKb` | {'int': 4931} |
| `boxSystemPssKb` | {'int': 4931} |
| `cookiePersistPssKb` | {'int': 4931} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4931} |
| `desktopOtherPssKb` | {'int': 4931} |
| `egressTunnelPssKb` | {'int': 4931} |
| `execDaemonPrimaryPssKb` | {'int': 4931} |
| `execDaemonWindowProcesses` | {'int': 4931} |
| `execDaemonWindowPssKb` | {'int': 4931} |
| `exitWatchPssKb` | {'int': 4931} |
| `kind` | {'str': 4931} |
| `memoryTuning` | {'bool': 4931} |
| `memoryWatchPssKb` | {'int': 4931} |
| `picomPssKb` | {'int': 4931} |
| `playwrightServerPssKb` | {'int': 4931} |
| `playwrightWorkerPssKb` | {'int': 4931} |
| `sandHostPssKb` | {'int': 4931} |
| `sessionSyncPssKb` | {'int': 4931} |
| `storeFusePssKb` | {'int': 4931} |
| `supervisorPssKb` | {'int': 4931} |
| `systemdJournaldPssKb` | {'int': 4931} |
| `systemdOtherPssKb` | {'int': 4931} |
| `trustAnchorsPssKb` | {'int': 4931} |
| `uaGovernorPssKb` | {'int': 4931} |
| `unrecognizedNodeProcesses` | {'int': 4931} |
| `unrecognizedNodePssKb` | {'int': 4931} |
| `unrecognizedOtherPssKb` | {'int': 4931} |
| `webBotAuthPssKb` | {'int': 4931} |
| `websockifyPssKb` | {'int': 4931} |
| `windowRouterPssKb` | {'int': 4931} |
| `x11vncPssKb` | {'int': 4931} |
| `xfcePanelPssKb` | {'int': 4931} |
| `xfwm4PssKb` | {'int': 4931} |
| `xvfbPssKb` | {'int': 4931} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1044} |
| `kind` | {'str': 1044} |
| `source` | {'str': 1044} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4931 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
