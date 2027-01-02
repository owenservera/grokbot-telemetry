# sandbox_telemetry_parse — 2027-01-02 03:00:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7120463 lines=10173
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4593 |
| `process_role_sample` | 4593 |
| `store_fuse_start` | 975 |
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
| `chromeBrowserPssKb` | {'int': 4593} |
| `chromeGpuPssKb` | {'int': 4593} |
| `chromeOtherPssKb` | {'int': 4593} |
| `chromeProcesses` | {'int': 4593} |
| `chromeProfiles` | {'int': 4593} |
| `chromeRendererMaxPssKb` | {'int': 4593} |
| `chromeRendererPssKb` | {'int': 4593} |
| `chromeRenderers` | {'int': 4593} |
| `chromeTabs` | {'int': 4593} |
| `chromeTabsProbedProfiles` | {'int': 4593} |
| `chromeUtilityPssKb` | {'int': 4593} |
| `desktopPssKb` | {'int': 4593} |
| `hostPssKb` | {'int': 4593} |
| `initMode` | {'str': 4593} |
| `kind` | {'str': 4593} |
| `memAvailableKb` | {'int': 4593} |
| `memTotalKb` | {'int': 4593} |
| `memoryTuning` | {'bool': 4593} |
| `otherPssKb` | {'int': 4593} |
| `processes` | {'int': 4593} |
| `pssFallbackProcesses` | {'int': 4593} |
| `pssShmemKb` | {'int': 4593} |
| `shmemKb` | {'int': 4593} |
| `systemdProcesses` | {'int': 4593} |
| `systemdPssKb` | {'int': 4593} |
| `tmpfsDevShmKb` | {'int': 4593} |
| `tmpfsOtherKb` | {'int': 4593} |
| `tmpfsRunKb` | {'int': 4593} |
| `tmpfsRunUserKb` | {'int': 4593} |
| `tmpfsTailnetKb` | {'int': 4593} |
| `tmpfsTotalUsedKb` | {'int': 4593} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4593} |
| `boundedLogPssKb` | {'int': 4593} |
| `boxNodeOtherPssKb` | {'int': 4593} |
| `boxSystemPssKb` | {'int': 4593} |
| `cookiePersistPssKb` | {'int': 4593} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4593} |
| `desktopOtherPssKb` | {'int': 4593} |
| `egressTunnelPssKb` | {'int': 4593} |
| `execDaemonPrimaryPssKb` | {'int': 4593} |
| `execDaemonWindowProcesses` | {'int': 4593} |
| `execDaemonWindowPssKb` | {'int': 4593} |
| `exitWatchPssKb` | {'int': 4593} |
| `kind` | {'str': 4593} |
| `memoryTuning` | {'bool': 4593} |
| `memoryWatchPssKb` | {'int': 4593} |
| `picomPssKb` | {'int': 4593} |
| `playwrightServerPssKb` | {'int': 4593} |
| `playwrightWorkerPssKb` | {'int': 4593} |
| `sandHostPssKb` | {'int': 4593} |
| `sessionSyncPssKb` | {'int': 4593} |
| `storeFusePssKb` | {'int': 4593} |
| `supervisorPssKb` | {'int': 4593} |
| `systemdJournaldPssKb` | {'int': 4593} |
| `systemdOtherPssKb` | {'int': 4593} |
| `trustAnchorsPssKb` | {'int': 4593} |
| `uaGovernorPssKb` | {'int': 4593} |
| `unrecognizedNodeProcesses` | {'int': 4593} |
| `unrecognizedNodePssKb` | {'int': 4593} |
| `unrecognizedOtherPssKb` | {'int': 4593} |
| `webBotAuthPssKb` | {'int': 4593} |
| `websockifyPssKb` | {'int': 4593} |
| `windowRouterPssKb` | {'int': 4593} |
| `x11vncPssKb` | {'int': 4593} |
| `xfcePanelPssKb` | {'int': 4593} |
| `xfwm4PssKb` | {'int': 4593} |
| `xvfbPssKb` | {'int': 4593} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 975} |
| `kind` | {'str': 975} |
| `source` | {'str': 975} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4593 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
