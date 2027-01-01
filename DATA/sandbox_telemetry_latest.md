# sandbox_telemetry_parse — 2027-01-01 09:49:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6008888 lines=8584
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3876 |
| `process_role_sample` | 3876 |
| `store_fuse_start` | 820 |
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
| `chromeBrowserPssKb` | {'int': 3876} |
| `chromeGpuPssKb` | {'int': 3876} |
| `chromeOtherPssKb` | {'int': 3876} |
| `chromeProcesses` | {'int': 3876} |
| `chromeProfiles` | {'int': 3876} |
| `chromeRendererMaxPssKb` | {'int': 3876} |
| `chromeRendererPssKb` | {'int': 3876} |
| `chromeRenderers` | {'int': 3876} |
| `chromeTabs` | {'int': 3876} |
| `chromeTabsProbedProfiles` | {'int': 3876} |
| `chromeUtilityPssKb` | {'int': 3876} |
| `desktopPssKb` | {'int': 3876} |
| `hostPssKb` | {'int': 3876} |
| `initMode` | {'str': 3876} |
| `kind` | {'str': 3876} |
| `memAvailableKb` | {'int': 3876} |
| `memTotalKb` | {'int': 3876} |
| `memoryTuning` | {'bool': 3876} |
| `otherPssKb` | {'int': 3876} |
| `processes` | {'int': 3876} |
| `pssFallbackProcesses` | {'int': 3876} |
| `pssShmemKb` | {'int': 3876} |
| `shmemKb` | {'int': 3876} |
| `systemdProcesses` | {'int': 3876} |
| `systemdPssKb` | {'int': 3876} |
| `tmpfsDevShmKb` | {'int': 3876} |
| `tmpfsOtherKb` | {'int': 3876} |
| `tmpfsRunKb` | {'int': 3876} |
| `tmpfsRunUserKb` | {'int': 3876} |
| `tmpfsTailnetKb` | {'int': 3876} |
| `tmpfsTotalUsedKb` | {'int': 3876} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3876} |
| `boundedLogPssKb` | {'int': 3876} |
| `boxNodeOtherPssKb` | {'int': 3876} |
| `boxSystemPssKb` | {'int': 3876} |
| `cookiePersistPssKb` | {'int': 3876} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3876} |
| `desktopOtherPssKb` | {'int': 3876} |
| `egressTunnelPssKb` | {'int': 3876} |
| `execDaemonPrimaryPssKb` | {'int': 3876} |
| `execDaemonWindowProcesses` | {'int': 3876} |
| `execDaemonWindowPssKb` | {'int': 3876} |
| `exitWatchPssKb` | {'int': 3876} |
| `kind` | {'str': 3876} |
| `memoryTuning` | {'bool': 3876} |
| `memoryWatchPssKb` | {'int': 3876} |
| `picomPssKb` | {'int': 3876} |
| `playwrightServerPssKb` | {'int': 3876} |
| `playwrightWorkerPssKb` | {'int': 3876} |
| `sandHostPssKb` | {'int': 3876} |
| `sessionSyncPssKb` | {'int': 3876} |
| `storeFusePssKb` | {'int': 3876} |
| `supervisorPssKb` | {'int': 3876} |
| `systemdJournaldPssKb` | {'int': 3876} |
| `systemdOtherPssKb` | {'int': 3876} |
| `trustAnchorsPssKb` | {'int': 3876} |
| `uaGovernorPssKb` | {'int': 3876} |
| `unrecognizedNodeProcesses` | {'int': 3876} |
| `unrecognizedNodePssKb` | {'int': 3876} |
| `unrecognizedOtherPssKb` | {'int': 3876} |
| `webBotAuthPssKb` | {'int': 3876} |
| `websockifyPssKb` | {'int': 3876} |
| `windowRouterPssKb` | {'int': 3876} |
| `x11vncPssKb` | {'int': 3876} |
| `xfcePanelPssKb` | {'int': 3876} |
| `xfwm4PssKb` | {'int': 3876} |
| `xvfbPssKb` | {'int': 3876} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 820} |
| `kind` | {'str': 820} |
| `source` | {'str': 820} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3876 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
