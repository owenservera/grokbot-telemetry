# sandbox_telemetry_parse — 2027-01-01 10:07:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6030500 lines=8614
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3890 |
| `process_role_sample` | 3890 |
| `store_fuse_start` | 822 |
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
| `chromeBrowserPssKb` | {'int': 3890} |
| `chromeGpuPssKb` | {'int': 3890} |
| `chromeOtherPssKb` | {'int': 3890} |
| `chromeProcesses` | {'int': 3890} |
| `chromeProfiles` | {'int': 3890} |
| `chromeRendererMaxPssKb` | {'int': 3890} |
| `chromeRendererPssKb` | {'int': 3890} |
| `chromeRenderers` | {'int': 3890} |
| `chromeTabs` | {'int': 3890} |
| `chromeTabsProbedProfiles` | {'int': 3890} |
| `chromeUtilityPssKb` | {'int': 3890} |
| `desktopPssKb` | {'int': 3890} |
| `hostPssKb` | {'int': 3890} |
| `initMode` | {'str': 3890} |
| `kind` | {'str': 3890} |
| `memAvailableKb` | {'int': 3890} |
| `memTotalKb` | {'int': 3890} |
| `memoryTuning` | {'bool': 3890} |
| `otherPssKb` | {'int': 3890} |
| `processes` | {'int': 3890} |
| `pssFallbackProcesses` | {'int': 3890} |
| `pssShmemKb` | {'int': 3890} |
| `shmemKb` | {'int': 3890} |
| `systemdProcesses` | {'int': 3890} |
| `systemdPssKb` | {'int': 3890} |
| `tmpfsDevShmKb` | {'int': 3890} |
| `tmpfsOtherKb` | {'int': 3890} |
| `tmpfsRunKb` | {'int': 3890} |
| `tmpfsRunUserKb` | {'int': 3890} |
| `tmpfsTailnetKb` | {'int': 3890} |
| `tmpfsTotalUsedKb` | {'int': 3890} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3890} |
| `boundedLogPssKb` | {'int': 3890} |
| `boxNodeOtherPssKb` | {'int': 3890} |
| `boxSystemPssKb` | {'int': 3890} |
| `cookiePersistPssKb` | {'int': 3890} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3890} |
| `desktopOtherPssKb` | {'int': 3890} |
| `egressTunnelPssKb` | {'int': 3890} |
| `execDaemonPrimaryPssKb` | {'int': 3890} |
| `execDaemonWindowProcesses` | {'int': 3890} |
| `execDaemonWindowPssKb` | {'int': 3890} |
| `exitWatchPssKb` | {'int': 3890} |
| `kind` | {'str': 3890} |
| `memoryTuning` | {'bool': 3890} |
| `memoryWatchPssKb` | {'int': 3890} |
| `picomPssKb` | {'int': 3890} |
| `playwrightServerPssKb` | {'int': 3890} |
| `playwrightWorkerPssKb` | {'int': 3890} |
| `sandHostPssKb` | {'int': 3890} |
| `sessionSyncPssKb` | {'int': 3890} |
| `storeFusePssKb` | {'int': 3890} |
| `supervisorPssKb` | {'int': 3890} |
| `systemdJournaldPssKb` | {'int': 3890} |
| `systemdOtherPssKb` | {'int': 3890} |
| `trustAnchorsPssKb` | {'int': 3890} |
| `uaGovernorPssKb` | {'int': 3890} |
| `unrecognizedNodeProcesses` | {'int': 3890} |
| `unrecognizedNodePssKb` | {'int': 3890} |
| `unrecognizedOtherPssKb` | {'int': 3890} |
| `webBotAuthPssKb` | {'int': 3890} |
| `websockifyPssKb` | {'int': 3890} |
| `windowRouterPssKb` | {'int': 3890} |
| `x11vncPssKb` | {'int': 3890} |
| `xfcePanelPssKb` | {'int': 3890} |
| `xfwm4PssKb` | {'int': 3890} |
| `xvfbPssKb` | {'int': 3890} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 822} |
| `kind` | {'str': 822} |
| `source` | {'str': 822} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3890 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
