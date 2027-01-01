# sandbox_telemetry_parse — 2027-01-01 08:20:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5923254 lines=8457
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3821 |
| `process_role_sample` | 3821 |
| `store_fuse_start` | 803 |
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
| `chromeBrowserPssKb` | {'int': 3821} |
| `chromeGpuPssKb` | {'int': 3821} |
| `chromeOtherPssKb` | {'int': 3821} |
| `chromeProcesses` | {'int': 3821} |
| `chromeProfiles` | {'int': 3821} |
| `chromeRendererMaxPssKb` | {'int': 3821} |
| `chromeRendererPssKb` | {'int': 3821} |
| `chromeRenderers` | {'int': 3821} |
| `chromeTabs` | {'int': 3821} |
| `chromeTabsProbedProfiles` | {'int': 3821} |
| `chromeUtilityPssKb` | {'int': 3821} |
| `desktopPssKb` | {'int': 3821} |
| `hostPssKb` | {'int': 3821} |
| `initMode` | {'str': 3821} |
| `kind` | {'str': 3821} |
| `memAvailableKb` | {'int': 3821} |
| `memTotalKb` | {'int': 3821} |
| `memoryTuning` | {'bool': 3821} |
| `otherPssKb` | {'int': 3821} |
| `processes` | {'int': 3821} |
| `pssFallbackProcesses` | {'int': 3821} |
| `pssShmemKb` | {'int': 3821} |
| `shmemKb` | {'int': 3821} |
| `systemdProcesses` | {'int': 3821} |
| `systemdPssKb` | {'int': 3821} |
| `tmpfsDevShmKb` | {'int': 3821} |
| `tmpfsOtherKb` | {'int': 3821} |
| `tmpfsRunKb` | {'int': 3821} |
| `tmpfsRunUserKb` | {'int': 3821} |
| `tmpfsTailnetKb` | {'int': 3821} |
| `tmpfsTotalUsedKb` | {'int': 3821} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3821} |
| `boundedLogPssKb` | {'int': 3821} |
| `boxNodeOtherPssKb` | {'int': 3821} |
| `boxSystemPssKb` | {'int': 3821} |
| `cookiePersistPssKb` | {'int': 3821} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3821} |
| `desktopOtherPssKb` | {'int': 3821} |
| `egressTunnelPssKb` | {'int': 3821} |
| `execDaemonPrimaryPssKb` | {'int': 3821} |
| `execDaemonWindowProcesses` | {'int': 3821} |
| `execDaemonWindowPssKb` | {'int': 3821} |
| `exitWatchPssKb` | {'int': 3821} |
| `kind` | {'str': 3821} |
| `memoryTuning` | {'bool': 3821} |
| `memoryWatchPssKb` | {'int': 3821} |
| `picomPssKb` | {'int': 3821} |
| `playwrightServerPssKb` | {'int': 3821} |
| `playwrightWorkerPssKb` | {'int': 3821} |
| `sandHostPssKb` | {'int': 3821} |
| `sessionSyncPssKb` | {'int': 3821} |
| `storeFusePssKb` | {'int': 3821} |
| `supervisorPssKb` | {'int': 3821} |
| `systemdJournaldPssKb` | {'int': 3821} |
| `systemdOtherPssKb` | {'int': 3821} |
| `trustAnchorsPssKb` | {'int': 3821} |
| `uaGovernorPssKb` | {'int': 3821} |
| `unrecognizedNodeProcesses` | {'int': 3821} |
| `unrecognizedNodePssKb` | {'int': 3821} |
| `unrecognizedOtherPssKb` | {'int': 3821} |
| `webBotAuthPssKb` | {'int': 3821} |
| `websockifyPssKb` | {'int': 3821} |
| `windowRouterPssKb` | {'int': 3821} |
| `x11vncPssKb` | {'int': 3821} |
| `xfcePanelPssKb` | {'int': 3821} |
| `xfwm4PssKb` | {'int': 3821} |
| `xvfbPssKb` | {'int': 3821} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 803} |
| `kind` | {'str': 803} |
| `source` | {'str': 803} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3821 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
