# sandbox_telemetry_parse — 2027-01-01 15:48:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6391822 lines=9132
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4123 |
| `process_role_sample` | 4123 |
| `store_fuse_start` | 874 |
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
| `chromeBrowserPssKb` | {'int': 4123} |
| `chromeGpuPssKb` | {'int': 4123} |
| `chromeOtherPssKb` | {'int': 4123} |
| `chromeProcesses` | {'int': 4123} |
| `chromeProfiles` | {'int': 4123} |
| `chromeRendererMaxPssKb` | {'int': 4123} |
| `chromeRendererPssKb` | {'int': 4123} |
| `chromeRenderers` | {'int': 4123} |
| `chromeTabs` | {'int': 4123} |
| `chromeTabsProbedProfiles` | {'int': 4123} |
| `chromeUtilityPssKb` | {'int': 4123} |
| `desktopPssKb` | {'int': 4123} |
| `hostPssKb` | {'int': 4123} |
| `initMode` | {'str': 4123} |
| `kind` | {'str': 4123} |
| `memAvailableKb` | {'int': 4123} |
| `memTotalKb` | {'int': 4123} |
| `memoryTuning` | {'bool': 4123} |
| `otherPssKb` | {'int': 4123} |
| `processes` | {'int': 4123} |
| `pssFallbackProcesses` | {'int': 4123} |
| `pssShmemKb` | {'int': 4123} |
| `shmemKb` | {'int': 4123} |
| `systemdProcesses` | {'int': 4123} |
| `systemdPssKb` | {'int': 4123} |
| `tmpfsDevShmKb` | {'int': 4123} |
| `tmpfsOtherKb` | {'int': 4123} |
| `tmpfsRunKb` | {'int': 4123} |
| `tmpfsRunUserKb` | {'int': 4123} |
| `tmpfsTailnetKb` | {'int': 4123} |
| `tmpfsTotalUsedKb` | {'int': 4123} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4123} |
| `boundedLogPssKb` | {'int': 4123} |
| `boxNodeOtherPssKb` | {'int': 4123} |
| `boxSystemPssKb` | {'int': 4123} |
| `cookiePersistPssKb` | {'int': 4123} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4123} |
| `desktopOtherPssKb` | {'int': 4123} |
| `egressTunnelPssKb` | {'int': 4123} |
| `execDaemonPrimaryPssKb` | {'int': 4123} |
| `execDaemonWindowProcesses` | {'int': 4123} |
| `execDaemonWindowPssKb` | {'int': 4123} |
| `exitWatchPssKb` | {'int': 4123} |
| `kind` | {'str': 4123} |
| `memoryTuning` | {'bool': 4123} |
| `memoryWatchPssKb` | {'int': 4123} |
| `picomPssKb` | {'int': 4123} |
| `playwrightServerPssKb` | {'int': 4123} |
| `playwrightWorkerPssKb` | {'int': 4123} |
| `sandHostPssKb` | {'int': 4123} |
| `sessionSyncPssKb` | {'int': 4123} |
| `storeFusePssKb` | {'int': 4123} |
| `supervisorPssKb` | {'int': 4123} |
| `systemdJournaldPssKb` | {'int': 4123} |
| `systemdOtherPssKb` | {'int': 4123} |
| `trustAnchorsPssKb` | {'int': 4123} |
| `uaGovernorPssKb` | {'int': 4123} |
| `unrecognizedNodeProcesses` | {'int': 4123} |
| `unrecognizedNodePssKb` | {'int': 4123} |
| `unrecognizedOtherPssKb` | {'int': 4123} |
| `webBotAuthPssKb` | {'int': 4123} |
| `websockifyPssKb` | {'int': 4123} |
| `windowRouterPssKb` | {'int': 4123} |
| `x11vncPssKb` | {'int': 4123} |
| `xfcePanelPssKb` | {'int': 4123} |
| `xfwm4PssKb` | {'int': 4123} |
| `xvfbPssKb` | {'int': 4123} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 874} |
| `kind` | {'str': 874} |
| `source` | {'str': 874} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4123 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
