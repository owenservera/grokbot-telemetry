# sandbox_telemetry_parse — 2027-01-01 22:46:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6838628 lines=9774
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4411 |
| `process_role_sample` | 4411 |
| `store_fuse_start` | 940 |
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
| `chromeBrowserPssKb` | {'int': 4411} |
| `chromeGpuPssKb` | {'int': 4411} |
| `chromeOtherPssKb` | {'int': 4411} |
| `chromeProcesses` | {'int': 4411} |
| `chromeProfiles` | {'int': 4411} |
| `chromeRendererMaxPssKb` | {'int': 4411} |
| `chromeRendererPssKb` | {'int': 4411} |
| `chromeRenderers` | {'int': 4411} |
| `chromeTabs` | {'int': 4411} |
| `chromeTabsProbedProfiles` | {'int': 4411} |
| `chromeUtilityPssKb` | {'int': 4411} |
| `desktopPssKb` | {'int': 4411} |
| `hostPssKb` | {'int': 4411} |
| `initMode` | {'str': 4411} |
| `kind` | {'str': 4411} |
| `memAvailableKb` | {'int': 4411} |
| `memTotalKb` | {'int': 4411} |
| `memoryTuning` | {'bool': 4411} |
| `otherPssKb` | {'int': 4411} |
| `processes` | {'int': 4411} |
| `pssFallbackProcesses` | {'int': 4411} |
| `pssShmemKb` | {'int': 4411} |
| `shmemKb` | {'int': 4411} |
| `systemdProcesses` | {'int': 4411} |
| `systemdPssKb` | {'int': 4411} |
| `tmpfsDevShmKb` | {'int': 4411} |
| `tmpfsOtherKb` | {'int': 4411} |
| `tmpfsRunKb` | {'int': 4411} |
| `tmpfsRunUserKb` | {'int': 4411} |
| `tmpfsTailnetKb` | {'int': 4411} |
| `tmpfsTotalUsedKb` | {'int': 4411} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4411} |
| `boundedLogPssKb` | {'int': 4411} |
| `boxNodeOtherPssKb` | {'int': 4411} |
| `boxSystemPssKb` | {'int': 4411} |
| `cookiePersistPssKb` | {'int': 4411} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4411} |
| `desktopOtherPssKb` | {'int': 4411} |
| `egressTunnelPssKb` | {'int': 4411} |
| `execDaemonPrimaryPssKb` | {'int': 4411} |
| `execDaemonWindowProcesses` | {'int': 4411} |
| `execDaemonWindowPssKb` | {'int': 4411} |
| `exitWatchPssKb` | {'int': 4411} |
| `kind` | {'str': 4411} |
| `memoryTuning` | {'bool': 4411} |
| `memoryWatchPssKb` | {'int': 4411} |
| `picomPssKb` | {'int': 4411} |
| `playwrightServerPssKb` | {'int': 4411} |
| `playwrightWorkerPssKb` | {'int': 4411} |
| `sandHostPssKb` | {'int': 4411} |
| `sessionSyncPssKb` | {'int': 4411} |
| `storeFusePssKb` | {'int': 4411} |
| `supervisorPssKb` | {'int': 4411} |
| `systemdJournaldPssKb` | {'int': 4411} |
| `systemdOtherPssKb` | {'int': 4411} |
| `trustAnchorsPssKb` | {'int': 4411} |
| `uaGovernorPssKb` | {'int': 4411} |
| `unrecognizedNodeProcesses` | {'int': 4411} |
| `unrecognizedNodePssKb` | {'int': 4411} |
| `unrecognizedOtherPssKb` | {'int': 4411} |
| `webBotAuthPssKb` | {'int': 4411} |
| `websockifyPssKb` | {'int': 4411} |
| `windowRouterPssKb` | {'int': 4411} |
| `x11vncPssKb` | {'int': 4411} |
| `xfcePanelPssKb` | {'int': 4411} |
| `xfwm4PssKb` | {'int': 4411} |
| `xvfbPssKb` | {'int': 4411} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 940} |
| `kind` | {'str': 940} |
| `source` | {'str': 940} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4411 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
