# sandbox_telemetry_parse — 2027-01-02 11:52:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7697184 lines=10996
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4965 |
| `process_role_sample` | 4965 |
| `store_fuse_start` | 1054 |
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
| `chromeBrowserPssKb` | {'int': 4965} |
| `chromeGpuPssKb` | {'int': 4965} |
| `chromeOtherPssKb` | {'int': 4965} |
| `chromeProcesses` | {'int': 4965} |
| `chromeProfiles` | {'int': 4965} |
| `chromeRendererMaxPssKb` | {'int': 4965} |
| `chromeRendererPssKb` | {'int': 4965} |
| `chromeRenderers` | {'int': 4965} |
| `chromeTabs` | {'int': 4965} |
| `chromeTabsProbedProfiles` | {'int': 4965} |
| `chromeUtilityPssKb` | {'int': 4965} |
| `desktopPssKb` | {'int': 4965} |
| `hostPssKb` | {'int': 4965} |
| `initMode` | {'str': 4965} |
| `kind` | {'str': 4965} |
| `memAvailableKb` | {'int': 4965} |
| `memTotalKb` | {'int': 4965} |
| `memoryTuning` | {'bool': 4965} |
| `otherPssKb` | {'int': 4965} |
| `processes` | {'int': 4965} |
| `pssFallbackProcesses` | {'int': 4965} |
| `pssShmemKb` | {'int': 4965} |
| `shmemKb` | {'int': 4965} |
| `systemdProcesses` | {'int': 4965} |
| `systemdPssKb` | {'int': 4965} |
| `tmpfsDevShmKb` | {'int': 4965} |
| `tmpfsOtherKb` | {'int': 4965} |
| `tmpfsRunKb` | {'int': 4965} |
| `tmpfsRunUserKb` | {'int': 4965} |
| `tmpfsTailnetKb` | {'int': 4965} |
| `tmpfsTotalUsedKb` | {'int': 4965} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4965} |
| `boundedLogPssKb` | {'int': 4965} |
| `boxNodeOtherPssKb` | {'int': 4965} |
| `boxSystemPssKb` | {'int': 4965} |
| `cookiePersistPssKb` | {'int': 4965} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4965} |
| `desktopOtherPssKb` | {'int': 4965} |
| `egressTunnelPssKb` | {'int': 4965} |
| `execDaemonPrimaryPssKb` | {'int': 4965} |
| `execDaemonWindowProcesses` | {'int': 4965} |
| `execDaemonWindowPssKb` | {'int': 4965} |
| `exitWatchPssKb` | {'int': 4965} |
| `kind` | {'str': 4965} |
| `memoryTuning` | {'bool': 4965} |
| `memoryWatchPssKb` | {'int': 4965} |
| `picomPssKb` | {'int': 4965} |
| `playwrightServerPssKb` | {'int': 4965} |
| `playwrightWorkerPssKb` | {'int': 4965} |
| `sandHostPssKb` | {'int': 4965} |
| `sessionSyncPssKb` | {'int': 4965} |
| `storeFusePssKb` | {'int': 4965} |
| `supervisorPssKb` | {'int': 4965} |
| `systemdJournaldPssKb` | {'int': 4965} |
| `systemdOtherPssKb` | {'int': 4965} |
| `trustAnchorsPssKb` | {'int': 4965} |
| `uaGovernorPssKb` | {'int': 4965} |
| `unrecognizedNodeProcesses` | {'int': 4965} |
| `unrecognizedNodePssKb` | {'int': 4965} |
| `unrecognizedOtherPssKb` | {'int': 4965} |
| `webBotAuthPssKb` | {'int': 4965} |
| `websockifyPssKb` | {'int': 4965} |
| `windowRouterPssKb` | {'int': 4965} |
| `x11vncPssKb` | {'int': 4965} |
| `xfcePanelPssKb` | {'int': 4965} |
| `xfwm4PssKb` | {'int': 4965} |
| `xvfbPssKb` | {'int': 4965} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1054} |
| `kind` | {'str': 1054} |
| `source` | {'str': 1054} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4965 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
