# sandbox_telemetry_parse — 2027-01-01 13:34:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6247884 lines=8929
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4030 |
| `process_role_sample` | 4030 |
| `store_fuse_start` | 857 |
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
| `chromeBrowserPssKb` | {'int': 4030} |
| `chromeGpuPssKb` | {'int': 4030} |
| `chromeOtherPssKb` | {'int': 4030} |
| `chromeProcesses` | {'int': 4030} |
| `chromeProfiles` | {'int': 4030} |
| `chromeRendererMaxPssKb` | {'int': 4030} |
| `chromeRendererPssKb` | {'int': 4030} |
| `chromeRenderers` | {'int': 4030} |
| `chromeTabs` | {'int': 4030} |
| `chromeTabsProbedProfiles` | {'int': 4030} |
| `chromeUtilityPssKb` | {'int': 4030} |
| `desktopPssKb` | {'int': 4030} |
| `hostPssKb` | {'int': 4030} |
| `initMode` | {'str': 4030} |
| `kind` | {'str': 4030} |
| `memAvailableKb` | {'int': 4030} |
| `memTotalKb` | {'int': 4030} |
| `memoryTuning` | {'bool': 4030} |
| `otherPssKb` | {'int': 4030} |
| `processes` | {'int': 4030} |
| `pssFallbackProcesses` | {'int': 4030} |
| `pssShmemKb` | {'int': 4030} |
| `shmemKb` | {'int': 4030} |
| `systemdProcesses` | {'int': 4030} |
| `systemdPssKb` | {'int': 4030} |
| `tmpfsDevShmKb` | {'int': 4030} |
| `tmpfsOtherKb` | {'int': 4030} |
| `tmpfsRunKb` | {'int': 4030} |
| `tmpfsRunUserKb` | {'int': 4030} |
| `tmpfsTailnetKb` | {'int': 4030} |
| `tmpfsTotalUsedKb` | {'int': 4030} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4030} |
| `boundedLogPssKb` | {'int': 4030} |
| `boxNodeOtherPssKb` | {'int': 4030} |
| `boxSystemPssKb` | {'int': 4030} |
| `cookiePersistPssKb` | {'int': 4030} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4030} |
| `desktopOtherPssKb` | {'int': 4030} |
| `egressTunnelPssKb` | {'int': 4030} |
| `execDaemonPrimaryPssKb` | {'int': 4030} |
| `execDaemonWindowProcesses` | {'int': 4030} |
| `execDaemonWindowPssKb` | {'int': 4030} |
| `exitWatchPssKb` | {'int': 4030} |
| `kind` | {'str': 4030} |
| `memoryTuning` | {'bool': 4030} |
| `memoryWatchPssKb` | {'int': 4030} |
| `picomPssKb` | {'int': 4030} |
| `playwrightServerPssKb` | {'int': 4030} |
| `playwrightWorkerPssKb` | {'int': 4030} |
| `sandHostPssKb` | {'int': 4030} |
| `sessionSyncPssKb` | {'int': 4030} |
| `storeFusePssKb` | {'int': 4030} |
| `supervisorPssKb` | {'int': 4030} |
| `systemdJournaldPssKb` | {'int': 4030} |
| `systemdOtherPssKb` | {'int': 4030} |
| `trustAnchorsPssKb` | {'int': 4030} |
| `uaGovernorPssKb` | {'int': 4030} |
| `unrecognizedNodeProcesses` | {'int': 4030} |
| `unrecognizedNodePssKb` | {'int': 4030} |
| `unrecognizedOtherPssKb` | {'int': 4030} |
| `webBotAuthPssKb` | {'int': 4030} |
| `websockifyPssKb` | {'int': 4030} |
| `windowRouterPssKb` | {'int': 4030} |
| `x11vncPssKb` | {'int': 4030} |
| `xfcePanelPssKb` | {'int': 4030} |
| `xfwm4PssKb` | {'int': 4030} |
| `xvfbPssKb` | {'int': 4030} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 857} |
| `kind` | {'str': 857} |
| `source` | {'str': 857} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4030 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
