# sandbox_telemetry_parse — 2027-01-02 02:43:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7104907 lines=10150
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4583 |
| `process_role_sample` | 4583 |
| `store_fuse_start` | 972 |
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
| `chromeBrowserPssKb` | {'int': 4583} |
| `chromeGpuPssKb` | {'int': 4583} |
| `chromeOtherPssKb` | {'int': 4583} |
| `chromeProcesses` | {'int': 4583} |
| `chromeProfiles` | {'int': 4583} |
| `chromeRendererMaxPssKb` | {'int': 4583} |
| `chromeRendererPssKb` | {'int': 4583} |
| `chromeRenderers` | {'int': 4583} |
| `chromeTabs` | {'int': 4583} |
| `chromeTabsProbedProfiles` | {'int': 4583} |
| `chromeUtilityPssKb` | {'int': 4583} |
| `desktopPssKb` | {'int': 4583} |
| `hostPssKb` | {'int': 4583} |
| `initMode` | {'str': 4583} |
| `kind` | {'str': 4583} |
| `memAvailableKb` | {'int': 4583} |
| `memTotalKb` | {'int': 4583} |
| `memoryTuning` | {'bool': 4583} |
| `otherPssKb` | {'int': 4583} |
| `processes` | {'int': 4583} |
| `pssFallbackProcesses` | {'int': 4583} |
| `pssShmemKb` | {'int': 4583} |
| `shmemKb` | {'int': 4583} |
| `systemdProcesses` | {'int': 4583} |
| `systemdPssKb` | {'int': 4583} |
| `tmpfsDevShmKb` | {'int': 4583} |
| `tmpfsOtherKb` | {'int': 4583} |
| `tmpfsRunKb` | {'int': 4583} |
| `tmpfsRunUserKb` | {'int': 4583} |
| `tmpfsTailnetKb` | {'int': 4583} |
| `tmpfsTotalUsedKb` | {'int': 4583} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4583} |
| `boundedLogPssKb` | {'int': 4583} |
| `boxNodeOtherPssKb` | {'int': 4583} |
| `boxSystemPssKb` | {'int': 4583} |
| `cookiePersistPssKb` | {'int': 4583} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4583} |
| `desktopOtherPssKb` | {'int': 4583} |
| `egressTunnelPssKb` | {'int': 4583} |
| `execDaemonPrimaryPssKb` | {'int': 4583} |
| `execDaemonWindowProcesses` | {'int': 4583} |
| `execDaemonWindowPssKb` | {'int': 4583} |
| `exitWatchPssKb` | {'int': 4583} |
| `kind` | {'str': 4583} |
| `memoryTuning` | {'bool': 4583} |
| `memoryWatchPssKb` | {'int': 4583} |
| `picomPssKb` | {'int': 4583} |
| `playwrightServerPssKb` | {'int': 4583} |
| `playwrightWorkerPssKb` | {'int': 4583} |
| `sandHostPssKb` | {'int': 4583} |
| `sessionSyncPssKb` | {'int': 4583} |
| `storeFusePssKb` | {'int': 4583} |
| `supervisorPssKb` | {'int': 4583} |
| `systemdJournaldPssKb` | {'int': 4583} |
| `systemdOtherPssKb` | {'int': 4583} |
| `trustAnchorsPssKb` | {'int': 4583} |
| `uaGovernorPssKb` | {'int': 4583} |
| `unrecognizedNodeProcesses` | {'int': 4583} |
| `unrecognizedNodePssKb` | {'int': 4583} |
| `unrecognizedOtherPssKb` | {'int': 4583} |
| `webBotAuthPssKb` | {'int': 4583} |
| `websockifyPssKb` | {'int': 4583} |
| `windowRouterPssKb` | {'int': 4583} |
| `x11vncPssKb` | {'int': 4583} |
| `xfcePanelPssKb` | {'int': 4583} |
| `xfwm4PssKb` | {'int': 4583} |
| `xvfbPssKb` | {'int': 4583} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 972} |
| `kind` | {'str': 972} |
| `source` | {'str': 972} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4583 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
