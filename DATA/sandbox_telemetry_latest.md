# sandbox_telemetry_parse — 2027-01-02 07:02:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7378055 lines=10543
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4759 |
| `process_role_sample` | 4759 |
| `store_fuse_start` | 1013 |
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
| `chromeBrowserPssKb` | {'int': 4759} |
| `chromeGpuPssKb` | {'int': 4759} |
| `chromeOtherPssKb` | {'int': 4759} |
| `chromeProcesses` | {'int': 4759} |
| `chromeProfiles` | {'int': 4759} |
| `chromeRendererMaxPssKb` | {'int': 4759} |
| `chromeRendererPssKb` | {'int': 4759} |
| `chromeRenderers` | {'int': 4759} |
| `chromeTabs` | {'int': 4759} |
| `chromeTabsProbedProfiles` | {'int': 4759} |
| `chromeUtilityPssKb` | {'int': 4759} |
| `desktopPssKb` | {'int': 4759} |
| `hostPssKb` | {'int': 4759} |
| `initMode` | {'str': 4759} |
| `kind` | {'str': 4759} |
| `memAvailableKb` | {'int': 4759} |
| `memTotalKb` | {'int': 4759} |
| `memoryTuning` | {'bool': 4759} |
| `otherPssKb` | {'int': 4759} |
| `processes` | {'int': 4759} |
| `pssFallbackProcesses` | {'int': 4759} |
| `pssShmemKb` | {'int': 4759} |
| `shmemKb` | {'int': 4759} |
| `systemdProcesses` | {'int': 4759} |
| `systemdPssKb` | {'int': 4759} |
| `tmpfsDevShmKb` | {'int': 4759} |
| `tmpfsOtherKb` | {'int': 4759} |
| `tmpfsRunKb` | {'int': 4759} |
| `tmpfsRunUserKb` | {'int': 4759} |
| `tmpfsTailnetKb` | {'int': 4759} |
| `tmpfsTotalUsedKb` | {'int': 4759} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4759} |
| `boundedLogPssKb` | {'int': 4759} |
| `boxNodeOtherPssKb` | {'int': 4759} |
| `boxSystemPssKb` | {'int': 4759} |
| `cookiePersistPssKb` | {'int': 4759} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4759} |
| `desktopOtherPssKb` | {'int': 4759} |
| `egressTunnelPssKb` | {'int': 4759} |
| `execDaemonPrimaryPssKb` | {'int': 4759} |
| `execDaemonWindowProcesses` | {'int': 4759} |
| `execDaemonWindowPssKb` | {'int': 4759} |
| `exitWatchPssKb` | {'int': 4759} |
| `kind` | {'str': 4759} |
| `memoryTuning` | {'bool': 4759} |
| `memoryWatchPssKb` | {'int': 4759} |
| `picomPssKb` | {'int': 4759} |
| `playwrightServerPssKb` | {'int': 4759} |
| `playwrightWorkerPssKb` | {'int': 4759} |
| `sandHostPssKb` | {'int': 4759} |
| `sessionSyncPssKb` | {'int': 4759} |
| `storeFusePssKb` | {'int': 4759} |
| `supervisorPssKb` | {'int': 4759} |
| `systemdJournaldPssKb` | {'int': 4759} |
| `systemdOtherPssKb` | {'int': 4759} |
| `trustAnchorsPssKb` | {'int': 4759} |
| `uaGovernorPssKb` | {'int': 4759} |
| `unrecognizedNodeProcesses` | {'int': 4759} |
| `unrecognizedNodePssKb` | {'int': 4759} |
| `unrecognizedOtherPssKb` | {'int': 4759} |
| `webBotAuthPssKb` | {'int': 4759} |
| `websockifyPssKb` | {'int': 4759} |
| `windowRouterPssKb` | {'int': 4759} |
| `x11vncPssKb` | {'int': 4759} |
| `xfcePanelPssKb` | {'int': 4759} |
| `xfwm4PssKb` | {'int': 4759} |
| `xvfbPssKb` | {'int': 4759} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1013} |
| `kind` | {'str': 1013} |
| `source` | {'str': 1013} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4759 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
