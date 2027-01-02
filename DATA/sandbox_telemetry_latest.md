# sandbox_telemetry_parse — 2027-01-02 15:57:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7959302 lines=11370
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5134 |
| `process_role_sample` | 5134 |
| `store_fuse_start` | 1090 |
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
| `chromeBrowserPssKb` | {'int': 5134} |
| `chromeGpuPssKb` | {'int': 5134} |
| `chromeOtherPssKb` | {'int': 5134} |
| `chromeProcesses` | {'int': 5134} |
| `chromeProfiles` | {'int': 5134} |
| `chromeRendererMaxPssKb` | {'int': 5134} |
| `chromeRendererPssKb` | {'int': 5134} |
| `chromeRenderers` | {'int': 5134} |
| `chromeTabs` | {'int': 5134} |
| `chromeTabsProbedProfiles` | {'int': 5134} |
| `chromeUtilityPssKb` | {'int': 5134} |
| `desktopPssKb` | {'int': 5134} |
| `hostPssKb` | {'int': 5134} |
| `initMode` | {'str': 5134} |
| `kind` | {'str': 5134} |
| `memAvailableKb` | {'int': 5134} |
| `memTotalKb` | {'int': 5134} |
| `memoryTuning` | {'bool': 5134} |
| `otherPssKb` | {'int': 5134} |
| `processes` | {'int': 5134} |
| `pssFallbackProcesses` | {'int': 5134} |
| `pssShmemKb` | {'int': 5134} |
| `shmemKb` | {'int': 5134} |
| `systemdProcesses` | {'int': 5134} |
| `systemdPssKb` | {'int': 5134} |
| `tmpfsDevShmKb` | {'int': 5134} |
| `tmpfsOtherKb` | {'int': 5134} |
| `tmpfsRunKb` | {'int': 5134} |
| `tmpfsRunUserKb` | {'int': 5134} |
| `tmpfsTailnetKb` | {'int': 5134} |
| `tmpfsTotalUsedKb` | {'int': 5134} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5134} |
| `boundedLogPssKb` | {'int': 5134} |
| `boxNodeOtherPssKb` | {'int': 5134} |
| `boxSystemPssKb` | {'int': 5134} |
| `cookiePersistPssKb` | {'int': 5134} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5134} |
| `desktopOtherPssKb` | {'int': 5134} |
| `egressTunnelPssKb` | {'int': 5134} |
| `execDaemonPrimaryPssKb` | {'int': 5134} |
| `execDaemonWindowProcesses` | {'int': 5134} |
| `execDaemonWindowPssKb` | {'int': 5134} |
| `exitWatchPssKb` | {'int': 5134} |
| `kind` | {'str': 5134} |
| `memoryTuning` | {'bool': 5134} |
| `memoryWatchPssKb` | {'int': 5134} |
| `picomPssKb` | {'int': 5134} |
| `playwrightServerPssKb` | {'int': 5134} |
| `playwrightWorkerPssKb` | {'int': 5134} |
| `sandHostPssKb` | {'int': 5134} |
| `sessionSyncPssKb` | {'int': 5134} |
| `storeFusePssKb` | {'int': 5134} |
| `supervisorPssKb` | {'int': 5134} |
| `systemdJournaldPssKb` | {'int': 5134} |
| `systemdOtherPssKb` | {'int': 5134} |
| `trustAnchorsPssKb` | {'int': 5134} |
| `uaGovernorPssKb` | {'int': 5134} |
| `unrecognizedNodeProcesses` | {'int': 5134} |
| `unrecognizedNodePssKb` | {'int': 5134} |
| `unrecognizedOtherPssKb` | {'int': 5134} |
| `webBotAuthPssKb` | {'int': 5134} |
| `websockifyPssKb` | {'int': 5134} |
| `windowRouterPssKb` | {'int': 5134} |
| `x11vncPssKb` | {'int': 5134} |
| `xfcePanelPssKb` | {'int': 5134} |
| `xfwm4PssKb` | {'int': 5134} |
| `xvfbPssKb` | {'int': 5134} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1090} |
| `kind` | {'str': 1090} |
| `source` | {'str': 1090} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5134 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
