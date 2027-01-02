# sandbox_telemetry_parse — 2027-01-02 07:34:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7412057 lines=10590
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4781 |
| `process_role_sample` | 4781 |
| `store_fuse_start` | 1016 |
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
| `chromeBrowserPssKb` | {'int': 4781} |
| `chromeGpuPssKb` | {'int': 4781} |
| `chromeOtherPssKb` | {'int': 4781} |
| `chromeProcesses` | {'int': 4781} |
| `chromeProfiles` | {'int': 4781} |
| `chromeRendererMaxPssKb` | {'int': 4781} |
| `chromeRendererPssKb` | {'int': 4781} |
| `chromeRenderers` | {'int': 4781} |
| `chromeTabs` | {'int': 4781} |
| `chromeTabsProbedProfiles` | {'int': 4781} |
| `chromeUtilityPssKb` | {'int': 4781} |
| `desktopPssKb` | {'int': 4781} |
| `hostPssKb` | {'int': 4781} |
| `initMode` | {'str': 4781} |
| `kind` | {'str': 4781} |
| `memAvailableKb` | {'int': 4781} |
| `memTotalKb` | {'int': 4781} |
| `memoryTuning` | {'bool': 4781} |
| `otherPssKb` | {'int': 4781} |
| `processes` | {'int': 4781} |
| `pssFallbackProcesses` | {'int': 4781} |
| `pssShmemKb` | {'int': 4781} |
| `shmemKb` | {'int': 4781} |
| `systemdProcesses` | {'int': 4781} |
| `systemdPssKb` | {'int': 4781} |
| `tmpfsDevShmKb` | {'int': 4781} |
| `tmpfsOtherKb` | {'int': 4781} |
| `tmpfsRunKb` | {'int': 4781} |
| `tmpfsRunUserKb` | {'int': 4781} |
| `tmpfsTailnetKb` | {'int': 4781} |
| `tmpfsTotalUsedKb` | {'int': 4781} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4781} |
| `boundedLogPssKb` | {'int': 4781} |
| `boxNodeOtherPssKb` | {'int': 4781} |
| `boxSystemPssKb` | {'int': 4781} |
| `cookiePersistPssKb` | {'int': 4781} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4781} |
| `desktopOtherPssKb` | {'int': 4781} |
| `egressTunnelPssKb` | {'int': 4781} |
| `execDaemonPrimaryPssKb` | {'int': 4781} |
| `execDaemonWindowProcesses` | {'int': 4781} |
| `execDaemonWindowPssKb` | {'int': 4781} |
| `exitWatchPssKb` | {'int': 4781} |
| `kind` | {'str': 4781} |
| `memoryTuning` | {'bool': 4781} |
| `memoryWatchPssKb` | {'int': 4781} |
| `picomPssKb` | {'int': 4781} |
| `playwrightServerPssKb` | {'int': 4781} |
| `playwrightWorkerPssKb` | {'int': 4781} |
| `sandHostPssKb` | {'int': 4781} |
| `sessionSyncPssKb` | {'int': 4781} |
| `storeFusePssKb` | {'int': 4781} |
| `supervisorPssKb` | {'int': 4781} |
| `systemdJournaldPssKb` | {'int': 4781} |
| `systemdOtherPssKb` | {'int': 4781} |
| `trustAnchorsPssKb` | {'int': 4781} |
| `uaGovernorPssKb` | {'int': 4781} |
| `unrecognizedNodeProcesses` | {'int': 4781} |
| `unrecognizedNodePssKb` | {'int': 4781} |
| `unrecognizedOtherPssKb` | {'int': 4781} |
| `webBotAuthPssKb` | {'int': 4781} |
| `websockifyPssKb` | {'int': 4781} |
| `windowRouterPssKb` | {'int': 4781} |
| `x11vncPssKb` | {'int': 4781} |
| `xfcePanelPssKb` | {'int': 4781} |
| `xfwm4PssKb` | {'int': 4781} |
| `xvfbPssKb` | {'int': 4781} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1016} |
| `kind` | {'str': 1016} |
| `source` | {'str': 1016} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4781 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
