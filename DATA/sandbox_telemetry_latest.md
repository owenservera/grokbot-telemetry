# sandbox_telemetry_parse — 2027-01-02 14:04:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7833899 lines=11194
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5053 |
| `process_role_sample` | 5053 |
| `store_fuse_start` | 1076 |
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
| `chromeBrowserPssKb` | {'int': 5053} |
| `chromeGpuPssKb` | {'int': 5053} |
| `chromeOtherPssKb` | {'int': 5053} |
| `chromeProcesses` | {'int': 5053} |
| `chromeProfiles` | {'int': 5053} |
| `chromeRendererMaxPssKb` | {'int': 5053} |
| `chromeRendererPssKb` | {'int': 5053} |
| `chromeRenderers` | {'int': 5053} |
| `chromeTabs` | {'int': 5053} |
| `chromeTabsProbedProfiles` | {'int': 5053} |
| `chromeUtilityPssKb` | {'int': 5053} |
| `desktopPssKb` | {'int': 5053} |
| `hostPssKb` | {'int': 5053} |
| `initMode` | {'str': 5053} |
| `kind` | {'str': 5053} |
| `memAvailableKb` | {'int': 5053} |
| `memTotalKb` | {'int': 5053} |
| `memoryTuning` | {'bool': 5053} |
| `otherPssKb` | {'int': 5053} |
| `processes` | {'int': 5053} |
| `pssFallbackProcesses` | {'int': 5053} |
| `pssShmemKb` | {'int': 5053} |
| `shmemKb` | {'int': 5053} |
| `systemdProcesses` | {'int': 5053} |
| `systemdPssKb` | {'int': 5053} |
| `tmpfsDevShmKb` | {'int': 5053} |
| `tmpfsOtherKb` | {'int': 5053} |
| `tmpfsRunKb` | {'int': 5053} |
| `tmpfsRunUserKb` | {'int': 5053} |
| `tmpfsTailnetKb` | {'int': 5053} |
| `tmpfsTotalUsedKb` | {'int': 5053} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5053} |
| `boundedLogPssKb` | {'int': 5053} |
| `boxNodeOtherPssKb` | {'int': 5053} |
| `boxSystemPssKb` | {'int': 5053} |
| `cookiePersistPssKb` | {'int': 5053} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5053} |
| `desktopOtherPssKb` | {'int': 5053} |
| `egressTunnelPssKb` | {'int': 5053} |
| `execDaemonPrimaryPssKb` | {'int': 5053} |
| `execDaemonWindowProcesses` | {'int': 5053} |
| `execDaemonWindowPssKb` | {'int': 5053} |
| `exitWatchPssKb` | {'int': 5053} |
| `kind` | {'str': 5053} |
| `memoryTuning` | {'bool': 5053} |
| `memoryWatchPssKb` | {'int': 5053} |
| `picomPssKb` | {'int': 5053} |
| `playwrightServerPssKb` | {'int': 5053} |
| `playwrightWorkerPssKb` | {'int': 5053} |
| `sandHostPssKb` | {'int': 5053} |
| `sessionSyncPssKb` | {'int': 5053} |
| `storeFusePssKb` | {'int': 5053} |
| `supervisorPssKb` | {'int': 5053} |
| `systemdJournaldPssKb` | {'int': 5053} |
| `systemdOtherPssKb` | {'int': 5053} |
| `trustAnchorsPssKb` | {'int': 5053} |
| `uaGovernorPssKb` | {'int': 5053} |
| `unrecognizedNodeProcesses` | {'int': 5053} |
| `unrecognizedNodePssKb` | {'int': 5053} |
| `unrecognizedOtherPssKb` | {'int': 5053} |
| `webBotAuthPssKb` | {'int': 5053} |
| `websockifyPssKb` | {'int': 5053} |
| `windowRouterPssKb` | {'int': 5053} |
| `x11vncPssKb` | {'int': 5053} |
| `xfcePanelPssKb` | {'int': 5053} |
| `xfwm4PssKb` | {'int': 5053} |
| `xvfbPssKb` | {'int': 5053} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1076} |
| `kind` | {'str': 1076} |
| `source` | {'str': 1076} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5053 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
