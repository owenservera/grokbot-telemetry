# sandbox_telemetry_parse — 2027-01-01 21:48:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6777967 lines=9685
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4372 |
| `process_role_sample` | 4372 |
| `store_fuse_start` | 929 |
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
| `chromeBrowserPssKb` | {'int': 4372} |
| `chromeGpuPssKb` | {'int': 4372} |
| `chromeOtherPssKb` | {'int': 4372} |
| `chromeProcesses` | {'int': 4372} |
| `chromeProfiles` | {'int': 4372} |
| `chromeRendererMaxPssKb` | {'int': 4372} |
| `chromeRendererPssKb` | {'int': 4372} |
| `chromeRenderers` | {'int': 4372} |
| `chromeTabs` | {'int': 4372} |
| `chromeTabsProbedProfiles` | {'int': 4372} |
| `chromeUtilityPssKb` | {'int': 4372} |
| `desktopPssKb` | {'int': 4372} |
| `hostPssKb` | {'int': 4372} |
| `initMode` | {'str': 4372} |
| `kind` | {'str': 4372} |
| `memAvailableKb` | {'int': 4372} |
| `memTotalKb` | {'int': 4372} |
| `memoryTuning` | {'bool': 4372} |
| `otherPssKb` | {'int': 4372} |
| `processes` | {'int': 4372} |
| `pssFallbackProcesses` | {'int': 4372} |
| `pssShmemKb` | {'int': 4372} |
| `shmemKb` | {'int': 4372} |
| `systemdProcesses` | {'int': 4372} |
| `systemdPssKb` | {'int': 4372} |
| `tmpfsDevShmKb` | {'int': 4372} |
| `tmpfsOtherKb` | {'int': 4372} |
| `tmpfsRunKb` | {'int': 4372} |
| `tmpfsRunUserKb` | {'int': 4372} |
| `tmpfsTailnetKb` | {'int': 4372} |
| `tmpfsTotalUsedKb` | {'int': 4372} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4372} |
| `boundedLogPssKb` | {'int': 4372} |
| `boxNodeOtherPssKb` | {'int': 4372} |
| `boxSystemPssKb` | {'int': 4372} |
| `cookiePersistPssKb` | {'int': 4372} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4372} |
| `desktopOtherPssKb` | {'int': 4372} |
| `egressTunnelPssKb` | {'int': 4372} |
| `execDaemonPrimaryPssKb` | {'int': 4372} |
| `execDaemonWindowProcesses` | {'int': 4372} |
| `execDaemonWindowPssKb` | {'int': 4372} |
| `exitWatchPssKb` | {'int': 4372} |
| `kind` | {'str': 4372} |
| `memoryTuning` | {'bool': 4372} |
| `memoryWatchPssKb` | {'int': 4372} |
| `picomPssKb` | {'int': 4372} |
| `playwrightServerPssKb` | {'int': 4372} |
| `playwrightWorkerPssKb` | {'int': 4372} |
| `sandHostPssKb` | {'int': 4372} |
| `sessionSyncPssKb` | {'int': 4372} |
| `storeFusePssKb` | {'int': 4372} |
| `supervisorPssKb` | {'int': 4372} |
| `systemdJournaldPssKb` | {'int': 4372} |
| `systemdOtherPssKb` | {'int': 4372} |
| `trustAnchorsPssKb` | {'int': 4372} |
| `uaGovernorPssKb` | {'int': 4372} |
| `unrecognizedNodeProcesses` | {'int': 4372} |
| `unrecognizedNodePssKb` | {'int': 4372} |
| `unrecognizedOtherPssKb` | {'int': 4372} |
| `webBotAuthPssKb` | {'int': 4372} |
| `websockifyPssKb` | {'int': 4372} |
| `windowRouterPssKb` | {'int': 4372} |
| `x11vncPssKb` | {'int': 4372} |
| `xfcePanelPssKb` | {'int': 4372} |
| `xfwm4PssKb` | {'int': 4372} |
| `xvfbPssKb` | {'int': 4372} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 929} |
| `kind` | {'str': 929} |
| `source` | {'str': 929} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4372 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
