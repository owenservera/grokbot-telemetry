# sandbox_telemetry_parse — 2027-01-02 05:15:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7263078 lines=10376
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4685 |
| `process_role_sample` | 4685 |
| `store_fuse_start` | 994 |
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
| `chromeBrowserPssKb` | {'int': 4685} |
| `chromeGpuPssKb` | {'int': 4685} |
| `chromeOtherPssKb` | {'int': 4685} |
| `chromeProcesses` | {'int': 4685} |
| `chromeProfiles` | {'int': 4685} |
| `chromeRendererMaxPssKb` | {'int': 4685} |
| `chromeRendererPssKb` | {'int': 4685} |
| `chromeRenderers` | {'int': 4685} |
| `chromeTabs` | {'int': 4685} |
| `chromeTabsProbedProfiles` | {'int': 4685} |
| `chromeUtilityPssKb` | {'int': 4685} |
| `desktopPssKb` | {'int': 4685} |
| `hostPssKb` | {'int': 4685} |
| `initMode` | {'str': 4685} |
| `kind` | {'str': 4685} |
| `memAvailableKb` | {'int': 4685} |
| `memTotalKb` | {'int': 4685} |
| `memoryTuning` | {'bool': 4685} |
| `otherPssKb` | {'int': 4685} |
| `processes` | {'int': 4685} |
| `pssFallbackProcesses` | {'int': 4685} |
| `pssShmemKb` | {'int': 4685} |
| `shmemKb` | {'int': 4685} |
| `systemdProcesses` | {'int': 4685} |
| `systemdPssKb` | {'int': 4685} |
| `tmpfsDevShmKb` | {'int': 4685} |
| `tmpfsOtherKb` | {'int': 4685} |
| `tmpfsRunKb` | {'int': 4685} |
| `tmpfsRunUserKb` | {'int': 4685} |
| `tmpfsTailnetKb` | {'int': 4685} |
| `tmpfsTotalUsedKb` | {'int': 4685} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4685} |
| `boundedLogPssKb` | {'int': 4685} |
| `boxNodeOtherPssKb` | {'int': 4685} |
| `boxSystemPssKb` | {'int': 4685} |
| `cookiePersistPssKb` | {'int': 4685} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4685} |
| `desktopOtherPssKb` | {'int': 4685} |
| `egressTunnelPssKb` | {'int': 4685} |
| `execDaemonPrimaryPssKb` | {'int': 4685} |
| `execDaemonWindowProcesses` | {'int': 4685} |
| `execDaemonWindowPssKb` | {'int': 4685} |
| `exitWatchPssKb` | {'int': 4685} |
| `kind` | {'str': 4685} |
| `memoryTuning` | {'bool': 4685} |
| `memoryWatchPssKb` | {'int': 4685} |
| `picomPssKb` | {'int': 4685} |
| `playwrightServerPssKb` | {'int': 4685} |
| `playwrightWorkerPssKb` | {'int': 4685} |
| `sandHostPssKb` | {'int': 4685} |
| `sessionSyncPssKb` | {'int': 4685} |
| `storeFusePssKb` | {'int': 4685} |
| `supervisorPssKb` | {'int': 4685} |
| `systemdJournaldPssKb` | {'int': 4685} |
| `systemdOtherPssKb` | {'int': 4685} |
| `trustAnchorsPssKb` | {'int': 4685} |
| `uaGovernorPssKb` | {'int': 4685} |
| `unrecognizedNodeProcesses` | {'int': 4685} |
| `unrecognizedNodePssKb` | {'int': 4685} |
| `unrecognizedOtherPssKb` | {'int': 4685} |
| `webBotAuthPssKb` | {'int': 4685} |
| `websockifyPssKb` | {'int': 4685} |
| `windowRouterPssKb` | {'int': 4685} |
| `x11vncPssKb` | {'int': 4685} |
| `xfcePanelPssKb` | {'int': 4685} |
| `xfwm4PssKb` | {'int': 4685} |
| `xvfbPssKb` | {'int': 4685} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 994} |
| `kind` | {'str': 994} |
| `source` | {'str': 994} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4685 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
