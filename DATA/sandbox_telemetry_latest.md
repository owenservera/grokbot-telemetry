# sandbox_telemetry_parse — 2027-01-02 17:17:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8058281 lines=11508
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5198 |
| `process_role_sample` | 5198 |
| `store_fuse_start` | 1098 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 5198} |
| `chromeGpuPssKb` | {'int': 5198} |
| `chromeOtherPssKb` | {'int': 5198} |
| `chromeProcesses` | {'int': 5198} |
| `chromeProfiles` | {'int': 5198} |
| `chromeRendererMaxPssKb` | {'int': 5198} |
| `chromeRendererPssKb` | {'int': 5198} |
| `chromeRenderers` | {'int': 5198} |
| `chromeTabs` | {'int': 5198} |
| `chromeTabsProbedProfiles` | {'int': 5198} |
| `chromeUtilityPssKb` | {'int': 5198} |
| `desktopPssKb` | {'int': 5198} |
| `hostPssKb` | {'int': 5198} |
| `initMode` | {'str': 5198} |
| `kind` | {'str': 5198} |
| `memAvailableKb` | {'int': 5198} |
| `memTotalKb` | {'int': 5198} |
| `memoryTuning` | {'bool': 5198} |
| `otherPssKb` | {'int': 5198} |
| `processes` | {'int': 5198} |
| `pssFallbackProcesses` | {'int': 5198} |
| `pssShmemKb` | {'int': 5198} |
| `shmemKb` | {'int': 5198} |
| `systemdProcesses` | {'int': 5198} |
| `systemdPssKb` | {'int': 5198} |
| `tmpfsDevShmKb` | {'int': 5198} |
| `tmpfsOtherKb` | {'int': 5198} |
| `tmpfsRunKb` | {'int': 5198} |
| `tmpfsRunUserKb` | {'int': 5198} |
| `tmpfsTailnetKb` | {'int': 5198} |
| `tmpfsTotalUsedKb` | {'int': 5198} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5198} |
| `boundedLogPssKb` | {'int': 5198} |
| `boxNodeOtherPssKb` | {'int': 5198} |
| `boxSystemPssKb` | {'int': 5198} |
| `cookiePersistPssKb` | {'int': 5198} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5198} |
| `desktopOtherPssKb` | {'int': 5198} |
| `egressTunnelPssKb` | {'int': 5198} |
| `execDaemonPrimaryPssKb` | {'int': 5198} |
| `execDaemonWindowProcesses` | {'int': 5198} |
| `execDaemonWindowPssKb` | {'int': 5198} |
| `exitWatchPssKb` | {'int': 5198} |
| `kind` | {'str': 5198} |
| `memoryTuning` | {'bool': 5198} |
| `memoryWatchPssKb` | {'int': 5198} |
| `picomPssKb` | {'int': 5198} |
| `playwrightServerPssKb` | {'int': 5198} |
| `playwrightWorkerPssKb` | {'int': 5198} |
| `sandHostPssKb` | {'int': 5198} |
| `sessionSyncPssKb` | {'int': 5198} |
| `storeFusePssKb` | {'int': 5198} |
| `supervisorPssKb` | {'int': 5198} |
| `systemdJournaldPssKb` | {'int': 5198} |
| `systemdOtherPssKb` | {'int': 5198} |
| `trustAnchorsPssKb` | {'int': 5198} |
| `uaGovernorPssKb` | {'int': 5198} |
| `unrecognizedNodeProcesses` | {'int': 5198} |
| `unrecognizedNodePssKb` | {'int': 5198} |
| `unrecognizedOtherPssKb` | {'int': 5198} |
| `webBotAuthPssKb` | {'int': 5198} |
| `websockifyPssKb` | {'int': 5198} |
| `windowRouterPssKb` | {'int': 5198} |
| `x11vncPssKb` | {'int': 5198} |
| `xfcePanelPssKb` | {'int': 5198} |
| `xfwm4PssKb` | {'int': 5198} |
| `xvfbPssKb` | {'int': 5198} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1098} |
| `kind` | {'str': 1098} |
| `source` | {'str': 1098} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5198 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
