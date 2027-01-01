# sandbox_telemetry_parse — 2027-01-01 17:37:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6518938 lines=9313
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4205 |
| `process_role_sample` | 4205 |
| `store_fuse_start` | 891 |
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
| `chromeBrowserPssKb` | {'int': 4205} |
| `chromeGpuPssKb` | {'int': 4205} |
| `chromeOtherPssKb` | {'int': 4205} |
| `chromeProcesses` | {'int': 4205} |
| `chromeProfiles` | {'int': 4205} |
| `chromeRendererMaxPssKb` | {'int': 4205} |
| `chromeRendererPssKb` | {'int': 4205} |
| `chromeRenderers` | {'int': 4205} |
| `chromeTabs` | {'int': 4205} |
| `chromeTabsProbedProfiles` | {'int': 4205} |
| `chromeUtilityPssKb` | {'int': 4205} |
| `desktopPssKb` | {'int': 4205} |
| `hostPssKb` | {'int': 4205} |
| `initMode` | {'str': 4205} |
| `kind` | {'str': 4205} |
| `memAvailableKb` | {'int': 4205} |
| `memTotalKb` | {'int': 4205} |
| `memoryTuning` | {'bool': 4205} |
| `otherPssKb` | {'int': 4205} |
| `processes` | {'int': 4205} |
| `pssFallbackProcesses` | {'int': 4205} |
| `pssShmemKb` | {'int': 4205} |
| `shmemKb` | {'int': 4205} |
| `systemdProcesses` | {'int': 4205} |
| `systemdPssKb` | {'int': 4205} |
| `tmpfsDevShmKb` | {'int': 4205} |
| `tmpfsOtherKb` | {'int': 4205} |
| `tmpfsRunKb` | {'int': 4205} |
| `tmpfsRunUserKb` | {'int': 4205} |
| `tmpfsTailnetKb` | {'int': 4205} |
| `tmpfsTotalUsedKb` | {'int': 4205} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4205} |
| `boundedLogPssKb` | {'int': 4205} |
| `boxNodeOtherPssKb` | {'int': 4205} |
| `boxSystemPssKb` | {'int': 4205} |
| `cookiePersistPssKb` | {'int': 4205} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4205} |
| `desktopOtherPssKb` | {'int': 4205} |
| `egressTunnelPssKb` | {'int': 4205} |
| `execDaemonPrimaryPssKb` | {'int': 4205} |
| `execDaemonWindowProcesses` | {'int': 4205} |
| `execDaemonWindowPssKb` | {'int': 4205} |
| `exitWatchPssKb` | {'int': 4205} |
| `kind` | {'str': 4205} |
| `memoryTuning` | {'bool': 4205} |
| `memoryWatchPssKb` | {'int': 4205} |
| `picomPssKb` | {'int': 4205} |
| `playwrightServerPssKb` | {'int': 4205} |
| `playwrightWorkerPssKb` | {'int': 4205} |
| `sandHostPssKb` | {'int': 4205} |
| `sessionSyncPssKb` | {'int': 4205} |
| `storeFusePssKb` | {'int': 4205} |
| `supervisorPssKb` | {'int': 4205} |
| `systemdJournaldPssKb` | {'int': 4205} |
| `systemdOtherPssKb` | {'int': 4205} |
| `trustAnchorsPssKb` | {'int': 4205} |
| `uaGovernorPssKb` | {'int': 4205} |
| `unrecognizedNodeProcesses` | {'int': 4205} |
| `unrecognizedNodePssKb` | {'int': 4205} |
| `unrecognizedOtherPssKb` | {'int': 4205} |
| `webBotAuthPssKb` | {'int': 4205} |
| `websockifyPssKb` | {'int': 4205} |
| `windowRouterPssKb` | {'int': 4205} |
| `x11vncPssKb` | {'int': 4205} |
| `xfcePanelPssKb` | {'int': 4205} |
| `xfwm4PssKb` | {'int': 4205} |
| `xvfbPssKb` | {'int': 4205} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 891} |
| `kind` | {'str': 891} |
| `source` | {'str': 891} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4205 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
