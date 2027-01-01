# sandbox_telemetry_parse — 2027-01-01 04:11:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5643919 lines=8055
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3641 |
| `process_role_sample` | 3641 |
| `store_fuse_start` | 761 |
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
| `chromeBrowserPssKb` | {'int': 3641} |
| `chromeGpuPssKb` | {'int': 3641} |
| `chromeOtherPssKb` | {'int': 3641} |
| `chromeProcesses` | {'int': 3641} |
| `chromeProfiles` | {'int': 3641} |
| `chromeRendererMaxPssKb` | {'int': 3641} |
| `chromeRendererPssKb` | {'int': 3641} |
| `chromeRenderers` | {'int': 3641} |
| `chromeTabs` | {'int': 3641} |
| `chromeTabsProbedProfiles` | {'int': 3641} |
| `chromeUtilityPssKb` | {'int': 3641} |
| `desktopPssKb` | {'int': 3641} |
| `hostPssKb` | {'int': 3641} |
| `initMode` | {'str': 3641} |
| `kind` | {'str': 3641} |
| `memAvailableKb` | {'int': 3641} |
| `memTotalKb` | {'int': 3641} |
| `memoryTuning` | {'bool': 3641} |
| `otherPssKb` | {'int': 3641} |
| `processes` | {'int': 3641} |
| `pssFallbackProcesses` | {'int': 3641} |
| `pssShmemKb` | {'int': 3641} |
| `shmemKb` | {'int': 3641} |
| `systemdProcesses` | {'int': 3641} |
| `systemdPssKb` | {'int': 3641} |
| `tmpfsDevShmKb` | {'int': 3641} |
| `tmpfsOtherKb` | {'int': 3641} |
| `tmpfsRunKb` | {'int': 3641} |
| `tmpfsRunUserKb` | {'int': 3641} |
| `tmpfsTailnetKb` | {'int': 3641} |
| `tmpfsTotalUsedKb` | {'int': 3641} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3641} |
| `boundedLogPssKb` | {'int': 3641} |
| `boxNodeOtherPssKb` | {'int': 3641} |
| `boxSystemPssKb` | {'int': 3641} |
| `cookiePersistPssKb` | {'int': 3641} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3641} |
| `desktopOtherPssKb` | {'int': 3641} |
| `egressTunnelPssKb` | {'int': 3641} |
| `execDaemonPrimaryPssKb` | {'int': 3641} |
| `execDaemonWindowProcesses` | {'int': 3641} |
| `execDaemonWindowPssKb` | {'int': 3641} |
| `exitWatchPssKb` | {'int': 3641} |
| `kind` | {'str': 3641} |
| `memoryTuning` | {'bool': 3641} |
| `memoryWatchPssKb` | {'int': 3641} |
| `picomPssKb` | {'int': 3641} |
| `playwrightServerPssKb` | {'int': 3641} |
| `playwrightWorkerPssKb` | {'int': 3641} |
| `sandHostPssKb` | {'int': 3641} |
| `sessionSyncPssKb` | {'int': 3641} |
| `storeFusePssKb` | {'int': 3641} |
| `supervisorPssKb` | {'int': 3641} |
| `systemdJournaldPssKb` | {'int': 3641} |
| `systemdOtherPssKb` | {'int': 3641} |
| `trustAnchorsPssKb` | {'int': 3641} |
| `uaGovernorPssKb` | {'int': 3641} |
| `unrecognizedNodeProcesses` | {'int': 3641} |
| `unrecognizedNodePssKb` | {'int': 3641} |
| `unrecognizedOtherPssKb` | {'int': 3641} |
| `webBotAuthPssKb` | {'int': 3641} |
| `websockifyPssKb` | {'int': 3641} |
| `windowRouterPssKb` | {'int': 3641} |
| `x11vncPssKb` | {'int': 3641} |
| `xfcePanelPssKb` | {'int': 3641} |
| `xfwm4PssKb` | {'int': 3641} |
| `xvfbPssKb` | {'int': 3641} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 761} |
| `kind` | {'str': 761} |
| `source` | {'str': 761} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3641 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
