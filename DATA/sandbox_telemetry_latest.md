# sandbox_telemetry_parse — 2027-01-02 11:12:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7656762 lines=10937
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4939 |
| `process_role_sample` | 4939 |
| `store_fuse_start` | 1047 |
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
| `chromeBrowserPssKb` | {'int': 4939} |
| `chromeGpuPssKb` | {'int': 4939} |
| `chromeOtherPssKb` | {'int': 4939} |
| `chromeProcesses` | {'int': 4939} |
| `chromeProfiles` | {'int': 4939} |
| `chromeRendererMaxPssKb` | {'int': 4939} |
| `chromeRendererPssKb` | {'int': 4939} |
| `chromeRenderers` | {'int': 4939} |
| `chromeTabs` | {'int': 4939} |
| `chromeTabsProbedProfiles` | {'int': 4939} |
| `chromeUtilityPssKb` | {'int': 4939} |
| `desktopPssKb` | {'int': 4939} |
| `hostPssKb` | {'int': 4939} |
| `initMode` | {'str': 4939} |
| `kind` | {'str': 4939} |
| `memAvailableKb` | {'int': 4939} |
| `memTotalKb` | {'int': 4939} |
| `memoryTuning` | {'bool': 4939} |
| `otherPssKb` | {'int': 4939} |
| `processes` | {'int': 4939} |
| `pssFallbackProcesses` | {'int': 4939} |
| `pssShmemKb` | {'int': 4939} |
| `shmemKb` | {'int': 4939} |
| `systemdProcesses` | {'int': 4939} |
| `systemdPssKb` | {'int': 4939} |
| `tmpfsDevShmKb` | {'int': 4939} |
| `tmpfsOtherKb` | {'int': 4939} |
| `tmpfsRunKb` | {'int': 4939} |
| `tmpfsRunUserKb` | {'int': 4939} |
| `tmpfsTailnetKb` | {'int': 4939} |
| `tmpfsTotalUsedKb` | {'int': 4939} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4939} |
| `boundedLogPssKb` | {'int': 4939} |
| `boxNodeOtherPssKb` | {'int': 4939} |
| `boxSystemPssKb` | {'int': 4939} |
| `cookiePersistPssKb` | {'int': 4939} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4939} |
| `desktopOtherPssKb` | {'int': 4939} |
| `egressTunnelPssKb` | {'int': 4939} |
| `execDaemonPrimaryPssKb` | {'int': 4939} |
| `execDaemonWindowProcesses` | {'int': 4939} |
| `execDaemonWindowPssKb` | {'int': 4939} |
| `exitWatchPssKb` | {'int': 4939} |
| `kind` | {'str': 4939} |
| `memoryTuning` | {'bool': 4939} |
| `memoryWatchPssKb` | {'int': 4939} |
| `picomPssKb` | {'int': 4939} |
| `playwrightServerPssKb` | {'int': 4939} |
| `playwrightWorkerPssKb` | {'int': 4939} |
| `sandHostPssKb` | {'int': 4939} |
| `sessionSyncPssKb` | {'int': 4939} |
| `storeFusePssKb` | {'int': 4939} |
| `supervisorPssKb` | {'int': 4939} |
| `systemdJournaldPssKb` | {'int': 4939} |
| `systemdOtherPssKb` | {'int': 4939} |
| `trustAnchorsPssKb` | {'int': 4939} |
| `uaGovernorPssKb` | {'int': 4939} |
| `unrecognizedNodeProcesses` | {'int': 4939} |
| `unrecognizedNodePssKb` | {'int': 4939} |
| `unrecognizedOtherPssKb` | {'int': 4939} |
| `webBotAuthPssKb` | {'int': 4939} |
| `websockifyPssKb` | {'int': 4939} |
| `windowRouterPssKb` | {'int': 4939} |
| `x11vncPssKb` | {'int': 4939} |
| `xfcePanelPssKb` | {'int': 4939} |
| `xfwm4PssKb` | {'int': 4939} |
| `xvfbPssKb` | {'int': 4939} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1047} |
| `kind` | {'str': 1047} |
| `source` | {'str': 1047} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4939 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
