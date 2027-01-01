# sandbox_telemetry_parse — 2027-01-01 18:49:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6584469 lines=9412
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4247 |
| `process_role_sample` | 4247 |
| `store_fuse_start` | 906 |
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
| `chromeBrowserPssKb` | {'int': 4247} |
| `chromeGpuPssKb` | {'int': 4247} |
| `chromeOtherPssKb` | {'int': 4247} |
| `chromeProcesses` | {'int': 4247} |
| `chromeProfiles` | {'int': 4247} |
| `chromeRendererMaxPssKb` | {'int': 4247} |
| `chromeRendererPssKb` | {'int': 4247} |
| `chromeRenderers` | {'int': 4247} |
| `chromeTabs` | {'int': 4247} |
| `chromeTabsProbedProfiles` | {'int': 4247} |
| `chromeUtilityPssKb` | {'int': 4247} |
| `desktopPssKb` | {'int': 4247} |
| `hostPssKb` | {'int': 4247} |
| `initMode` | {'str': 4247} |
| `kind` | {'str': 4247} |
| `memAvailableKb` | {'int': 4247} |
| `memTotalKb` | {'int': 4247} |
| `memoryTuning` | {'bool': 4247} |
| `otherPssKb` | {'int': 4247} |
| `processes` | {'int': 4247} |
| `pssFallbackProcesses` | {'int': 4247} |
| `pssShmemKb` | {'int': 4247} |
| `shmemKb` | {'int': 4247} |
| `systemdProcesses` | {'int': 4247} |
| `systemdPssKb` | {'int': 4247} |
| `tmpfsDevShmKb` | {'int': 4247} |
| `tmpfsOtherKb` | {'int': 4247} |
| `tmpfsRunKb` | {'int': 4247} |
| `tmpfsRunUserKb` | {'int': 4247} |
| `tmpfsTailnetKb` | {'int': 4247} |
| `tmpfsTotalUsedKb` | {'int': 4247} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4247} |
| `boundedLogPssKb` | {'int': 4247} |
| `boxNodeOtherPssKb` | {'int': 4247} |
| `boxSystemPssKb` | {'int': 4247} |
| `cookiePersistPssKb` | {'int': 4247} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4247} |
| `desktopOtherPssKb` | {'int': 4247} |
| `egressTunnelPssKb` | {'int': 4247} |
| `execDaemonPrimaryPssKb` | {'int': 4247} |
| `execDaemonWindowProcesses` | {'int': 4247} |
| `execDaemonWindowPssKb` | {'int': 4247} |
| `exitWatchPssKb` | {'int': 4247} |
| `kind` | {'str': 4247} |
| `memoryTuning` | {'bool': 4247} |
| `memoryWatchPssKb` | {'int': 4247} |
| `picomPssKb` | {'int': 4247} |
| `playwrightServerPssKb` | {'int': 4247} |
| `playwrightWorkerPssKb` | {'int': 4247} |
| `sandHostPssKb` | {'int': 4247} |
| `sessionSyncPssKb` | {'int': 4247} |
| `storeFusePssKb` | {'int': 4247} |
| `supervisorPssKb` | {'int': 4247} |
| `systemdJournaldPssKb` | {'int': 4247} |
| `systemdOtherPssKb` | {'int': 4247} |
| `trustAnchorsPssKb` | {'int': 4247} |
| `uaGovernorPssKb` | {'int': 4247} |
| `unrecognizedNodeProcesses` | {'int': 4247} |
| `unrecognizedNodePssKb` | {'int': 4247} |
| `unrecognizedOtherPssKb` | {'int': 4247} |
| `webBotAuthPssKb` | {'int': 4247} |
| `websockifyPssKb` | {'int': 4247} |
| `windowRouterPssKb` | {'int': 4247} |
| `x11vncPssKb` | {'int': 4247} |
| `xfcePanelPssKb` | {'int': 4247} |
| `xfwm4PssKb` | {'int': 4247} |
| `xvfbPssKb` | {'int': 4247} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 906} |
| `kind` | {'str': 906} |
| `source` | {'str': 906} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4247 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
