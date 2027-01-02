# sandbox_telemetry_parse — 2027-01-02 15:21:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7908401 lines=11301
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5101 |
| `process_role_sample` | 5101 |
| `store_fuse_start` | 1087 |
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
| `chromeBrowserPssKb` | {'int': 5101} |
| `chromeGpuPssKb` | {'int': 5101} |
| `chromeOtherPssKb` | {'int': 5101} |
| `chromeProcesses` | {'int': 5101} |
| `chromeProfiles` | {'int': 5101} |
| `chromeRendererMaxPssKb` | {'int': 5101} |
| `chromeRendererPssKb` | {'int': 5101} |
| `chromeRenderers` | {'int': 5101} |
| `chromeTabs` | {'int': 5101} |
| `chromeTabsProbedProfiles` | {'int': 5101} |
| `chromeUtilityPssKb` | {'int': 5101} |
| `desktopPssKb` | {'int': 5101} |
| `hostPssKb` | {'int': 5101} |
| `initMode` | {'str': 5101} |
| `kind` | {'str': 5101} |
| `memAvailableKb` | {'int': 5101} |
| `memTotalKb` | {'int': 5101} |
| `memoryTuning` | {'bool': 5101} |
| `otherPssKb` | {'int': 5101} |
| `processes` | {'int': 5101} |
| `pssFallbackProcesses` | {'int': 5101} |
| `pssShmemKb` | {'int': 5101} |
| `shmemKb` | {'int': 5101} |
| `systemdProcesses` | {'int': 5101} |
| `systemdPssKb` | {'int': 5101} |
| `tmpfsDevShmKb` | {'int': 5101} |
| `tmpfsOtherKb` | {'int': 5101} |
| `tmpfsRunKb` | {'int': 5101} |
| `tmpfsRunUserKb` | {'int': 5101} |
| `tmpfsTailnetKb` | {'int': 5101} |
| `tmpfsTotalUsedKb` | {'int': 5101} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5101} |
| `boundedLogPssKb` | {'int': 5101} |
| `boxNodeOtherPssKb` | {'int': 5101} |
| `boxSystemPssKb` | {'int': 5101} |
| `cookiePersistPssKb` | {'int': 5101} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5101} |
| `desktopOtherPssKb` | {'int': 5101} |
| `egressTunnelPssKb` | {'int': 5101} |
| `execDaemonPrimaryPssKb` | {'int': 5101} |
| `execDaemonWindowProcesses` | {'int': 5101} |
| `execDaemonWindowPssKb` | {'int': 5101} |
| `exitWatchPssKb` | {'int': 5101} |
| `kind` | {'str': 5101} |
| `memoryTuning` | {'bool': 5101} |
| `memoryWatchPssKb` | {'int': 5101} |
| `picomPssKb` | {'int': 5101} |
| `playwrightServerPssKb` | {'int': 5101} |
| `playwrightWorkerPssKb` | {'int': 5101} |
| `sandHostPssKb` | {'int': 5101} |
| `sessionSyncPssKb` | {'int': 5101} |
| `storeFusePssKb` | {'int': 5101} |
| `supervisorPssKb` | {'int': 5101} |
| `systemdJournaldPssKb` | {'int': 5101} |
| `systemdOtherPssKb` | {'int': 5101} |
| `trustAnchorsPssKb` | {'int': 5101} |
| `uaGovernorPssKb` | {'int': 5101} |
| `unrecognizedNodeProcesses` | {'int': 5101} |
| `unrecognizedNodePssKb` | {'int': 5101} |
| `unrecognizedOtherPssKb` | {'int': 5101} |
| `webBotAuthPssKb` | {'int': 5101} |
| `websockifyPssKb` | {'int': 5101} |
| `windowRouterPssKb` | {'int': 5101} |
| `x11vncPssKb` | {'int': 5101} |
| `xfcePanelPssKb` | {'int': 5101} |
| `xfwm4PssKb` | {'int': 5101} |
| `xvfbPssKb` | {'int': 5101} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1087} |
| `kind` | {'str': 1087} |
| `source` | {'str': 1087} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5101 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
