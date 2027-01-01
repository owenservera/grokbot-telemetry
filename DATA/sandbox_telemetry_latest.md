# sandbox_telemetry_parse — 2027-01-01 11:59:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6153189 lines=8792
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3969 |
| `process_role_sample` | 3969 |
| `store_fuse_start` | 842 |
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
| `chromeBrowserPssKb` | {'int': 3969} |
| `chromeGpuPssKb` | {'int': 3969} |
| `chromeOtherPssKb` | {'int': 3969} |
| `chromeProcesses` | {'int': 3969} |
| `chromeProfiles` | {'int': 3969} |
| `chromeRendererMaxPssKb` | {'int': 3969} |
| `chromeRendererPssKb` | {'int': 3969} |
| `chromeRenderers` | {'int': 3969} |
| `chromeTabs` | {'int': 3969} |
| `chromeTabsProbedProfiles` | {'int': 3969} |
| `chromeUtilityPssKb` | {'int': 3969} |
| `desktopPssKb` | {'int': 3969} |
| `hostPssKb` | {'int': 3969} |
| `initMode` | {'str': 3969} |
| `kind` | {'str': 3969} |
| `memAvailableKb` | {'int': 3969} |
| `memTotalKb` | {'int': 3969} |
| `memoryTuning` | {'bool': 3969} |
| `otherPssKb` | {'int': 3969} |
| `processes` | {'int': 3969} |
| `pssFallbackProcesses` | {'int': 3969} |
| `pssShmemKb` | {'int': 3969} |
| `shmemKb` | {'int': 3969} |
| `systemdProcesses` | {'int': 3969} |
| `systemdPssKb` | {'int': 3969} |
| `tmpfsDevShmKb` | {'int': 3969} |
| `tmpfsOtherKb` | {'int': 3969} |
| `tmpfsRunKb` | {'int': 3969} |
| `tmpfsRunUserKb` | {'int': 3969} |
| `tmpfsTailnetKb` | {'int': 3969} |
| `tmpfsTotalUsedKb` | {'int': 3969} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3969} |
| `boundedLogPssKb` | {'int': 3969} |
| `boxNodeOtherPssKb` | {'int': 3969} |
| `boxSystemPssKb` | {'int': 3969} |
| `cookiePersistPssKb` | {'int': 3969} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3969} |
| `desktopOtherPssKb` | {'int': 3969} |
| `egressTunnelPssKb` | {'int': 3969} |
| `execDaemonPrimaryPssKb` | {'int': 3969} |
| `execDaemonWindowProcesses` | {'int': 3969} |
| `execDaemonWindowPssKb` | {'int': 3969} |
| `exitWatchPssKb` | {'int': 3969} |
| `kind` | {'str': 3969} |
| `memoryTuning` | {'bool': 3969} |
| `memoryWatchPssKb` | {'int': 3969} |
| `picomPssKb` | {'int': 3969} |
| `playwrightServerPssKb` | {'int': 3969} |
| `playwrightWorkerPssKb` | {'int': 3969} |
| `sandHostPssKb` | {'int': 3969} |
| `sessionSyncPssKb` | {'int': 3969} |
| `storeFusePssKb` | {'int': 3969} |
| `supervisorPssKb` | {'int': 3969} |
| `systemdJournaldPssKb` | {'int': 3969} |
| `systemdOtherPssKb` | {'int': 3969} |
| `trustAnchorsPssKb` | {'int': 3969} |
| `uaGovernorPssKb` | {'int': 3969} |
| `unrecognizedNodeProcesses` | {'int': 3969} |
| `unrecognizedNodePssKb` | {'int': 3969} |
| `unrecognizedOtherPssKb` | {'int': 3969} |
| `webBotAuthPssKb` | {'int': 3969} |
| `websockifyPssKb` | {'int': 3969} |
| `windowRouterPssKb` | {'int': 3969} |
| `x11vncPssKb` | {'int': 3969} |
| `xfcePanelPssKb` | {'int': 3969} |
| `xfwm4PssKb` | {'int': 3969} |
| `xvfbPssKb` | {'int': 3969} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 842} |
| `kind` | {'str': 842} |
| `source` | {'str': 842} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3969 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
