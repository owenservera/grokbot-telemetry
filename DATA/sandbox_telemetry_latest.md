# sandbox_telemetry_parse — 2027-01-01 23:00:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6851114 lines=9793
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4419 |
| `process_role_sample` | 4419 |
| `store_fuse_start` | 943 |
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
| `chromeBrowserPssKb` | {'int': 4419} |
| `chromeGpuPssKb` | {'int': 4419} |
| `chromeOtherPssKb` | {'int': 4419} |
| `chromeProcesses` | {'int': 4419} |
| `chromeProfiles` | {'int': 4419} |
| `chromeRendererMaxPssKb` | {'int': 4419} |
| `chromeRendererPssKb` | {'int': 4419} |
| `chromeRenderers` | {'int': 4419} |
| `chromeTabs` | {'int': 4419} |
| `chromeTabsProbedProfiles` | {'int': 4419} |
| `chromeUtilityPssKb` | {'int': 4419} |
| `desktopPssKb` | {'int': 4419} |
| `hostPssKb` | {'int': 4419} |
| `initMode` | {'str': 4419} |
| `kind` | {'str': 4419} |
| `memAvailableKb` | {'int': 4419} |
| `memTotalKb` | {'int': 4419} |
| `memoryTuning` | {'bool': 4419} |
| `otherPssKb` | {'int': 4419} |
| `processes` | {'int': 4419} |
| `pssFallbackProcesses` | {'int': 4419} |
| `pssShmemKb` | {'int': 4419} |
| `shmemKb` | {'int': 4419} |
| `systemdProcesses` | {'int': 4419} |
| `systemdPssKb` | {'int': 4419} |
| `tmpfsDevShmKb` | {'int': 4419} |
| `tmpfsOtherKb` | {'int': 4419} |
| `tmpfsRunKb` | {'int': 4419} |
| `tmpfsRunUserKb` | {'int': 4419} |
| `tmpfsTailnetKb` | {'int': 4419} |
| `tmpfsTotalUsedKb` | {'int': 4419} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4419} |
| `boundedLogPssKb` | {'int': 4419} |
| `boxNodeOtherPssKb` | {'int': 4419} |
| `boxSystemPssKb` | {'int': 4419} |
| `cookiePersistPssKb` | {'int': 4419} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4419} |
| `desktopOtherPssKb` | {'int': 4419} |
| `egressTunnelPssKb` | {'int': 4419} |
| `execDaemonPrimaryPssKb` | {'int': 4419} |
| `execDaemonWindowProcesses` | {'int': 4419} |
| `execDaemonWindowPssKb` | {'int': 4419} |
| `exitWatchPssKb` | {'int': 4419} |
| `kind` | {'str': 4419} |
| `memoryTuning` | {'bool': 4419} |
| `memoryWatchPssKb` | {'int': 4419} |
| `picomPssKb` | {'int': 4419} |
| `playwrightServerPssKb` | {'int': 4419} |
| `playwrightWorkerPssKb` | {'int': 4419} |
| `sandHostPssKb` | {'int': 4419} |
| `sessionSyncPssKb` | {'int': 4419} |
| `storeFusePssKb` | {'int': 4419} |
| `supervisorPssKb` | {'int': 4419} |
| `systemdJournaldPssKb` | {'int': 4419} |
| `systemdOtherPssKb` | {'int': 4419} |
| `trustAnchorsPssKb` | {'int': 4419} |
| `uaGovernorPssKb` | {'int': 4419} |
| `unrecognizedNodeProcesses` | {'int': 4419} |
| `unrecognizedNodePssKb` | {'int': 4419} |
| `unrecognizedOtherPssKb` | {'int': 4419} |
| `webBotAuthPssKb` | {'int': 4419} |
| `websockifyPssKb` | {'int': 4419} |
| `windowRouterPssKb` | {'int': 4419} |
| `x11vncPssKb` | {'int': 4419} |
| `xfcePanelPssKb` | {'int': 4419} |
| `xfwm4PssKb` | {'int': 4419} |
| `xvfbPssKb` | {'int': 4419} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 943} |
| `kind` | {'str': 943} |
| `source` | {'str': 943} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4419 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
