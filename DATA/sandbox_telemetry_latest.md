# sandbox_telemetry_parse — 2027-01-01 03:24:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5601893 lines=7993
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3614 |
| `process_role_sample` | 3614 |
| `store_fuse_start` | 753 |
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
| `chromeBrowserPssKb` | {'int': 3614} |
| `chromeGpuPssKb` | {'int': 3614} |
| `chromeOtherPssKb` | {'int': 3614} |
| `chromeProcesses` | {'int': 3614} |
| `chromeProfiles` | {'int': 3614} |
| `chromeRendererMaxPssKb` | {'int': 3614} |
| `chromeRendererPssKb` | {'int': 3614} |
| `chromeRenderers` | {'int': 3614} |
| `chromeTabs` | {'int': 3614} |
| `chromeTabsProbedProfiles` | {'int': 3614} |
| `chromeUtilityPssKb` | {'int': 3614} |
| `desktopPssKb` | {'int': 3614} |
| `hostPssKb` | {'int': 3614} |
| `initMode` | {'str': 3614} |
| `kind` | {'str': 3614} |
| `memAvailableKb` | {'int': 3614} |
| `memTotalKb` | {'int': 3614} |
| `memoryTuning` | {'bool': 3614} |
| `otherPssKb` | {'int': 3614} |
| `processes` | {'int': 3614} |
| `pssFallbackProcesses` | {'int': 3614} |
| `pssShmemKb` | {'int': 3614} |
| `shmemKb` | {'int': 3614} |
| `systemdProcesses` | {'int': 3614} |
| `systemdPssKb` | {'int': 3614} |
| `tmpfsDevShmKb` | {'int': 3614} |
| `tmpfsOtherKb` | {'int': 3614} |
| `tmpfsRunKb` | {'int': 3614} |
| `tmpfsRunUserKb` | {'int': 3614} |
| `tmpfsTailnetKb` | {'int': 3614} |
| `tmpfsTotalUsedKb` | {'int': 3614} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3614} |
| `boundedLogPssKb` | {'int': 3614} |
| `boxNodeOtherPssKb` | {'int': 3614} |
| `boxSystemPssKb` | {'int': 3614} |
| `cookiePersistPssKb` | {'int': 3614} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3614} |
| `desktopOtherPssKb` | {'int': 3614} |
| `egressTunnelPssKb` | {'int': 3614} |
| `execDaemonPrimaryPssKb` | {'int': 3614} |
| `execDaemonWindowProcesses` | {'int': 3614} |
| `execDaemonWindowPssKb` | {'int': 3614} |
| `exitWatchPssKb` | {'int': 3614} |
| `kind` | {'str': 3614} |
| `memoryTuning` | {'bool': 3614} |
| `memoryWatchPssKb` | {'int': 3614} |
| `picomPssKb` | {'int': 3614} |
| `playwrightServerPssKb` | {'int': 3614} |
| `playwrightWorkerPssKb` | {'int': 3614} |
| `sandHostPssKb` | {'int': 3614} |
| `sessionSyncPssKb` | {'int': 3614} |
| `storeFusePssKb` | {'int': 3614} |
| `supervisorPssKb` | {'int': 3614} |
| `systemdJournaldPssKb` | {'int': 3614} |
| `systemdOtherPssKb` | {'int': 3614} |
| `trustAnchorsPssKb` | {'int': 3614} |
| `uaGovernorPssKb` | {'int': 3614} |
| `unrecognizedNodeProcesses` | {'int': 3614} |
| `unrecognizedNodePssKb` | {'int': 3614} |
| `unrecognizedOtherPssKb` | {'int': 3614} |
| `webBotAuthPssKb` | {'int': 3614} |
| `websockifyPssKb` | {'int': 3614} |
| `windowRouterPssKb` | {'int': 3614} |
| `x11vncPssKb` | {'int': 3614} |
| `xfcePanelPssKb` | {'int': 3614} |
| `xfwm4PssKb` | {'int': 3614} |
| `xvfbPssKb` | {'int': 3614} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 753} |
| `kind` | {'str': 753} |
| `source` | {'str': 753} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3614 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
