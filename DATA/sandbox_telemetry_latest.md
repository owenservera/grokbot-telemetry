# sandbox_telemetry_parse — 2027-01-02 11:56:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7701862 lines=11003
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4968 |
| `process_role_sample` | 4968 |
| `store_fuse_start` | 1055 |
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
| `chromeBrowserPssKb` | {'int': 4968} |
| `chromeGpuPssKb` | {'int': 4968} |
| `chromeOtherPssKb` | {'int': 4968} |
| `chromeProcesses` | {'int': 4968} |
| `chromeProfiles` | {'int': 4968} |
| `chromeRendererMaxPssKb` | {'int': 4968} |
| `chromeRendererPssKb` | {'int': 4968} |
| `chromeRenderers` | {'int': 4968} |
| `chromeTabs` | {'int': 4968} |
| `chromeTabsProbedProfiles` | {'int': 4968} |
| `chromeUtilityPssKb` | {'int': 4968} |
| `desktopPssKb` | {'int': 4968} |
| `hostPssKb` | {'int': 4968} |
| `initMode` | {'str': 4968} |
| `kind` | {'str': 4968} |
| `memAvailableKb` | {'int': 4968} |
| `memTotalKb` | {'int': 4968} |
| `memoryTuning` | {'bool': 4968} |
| `otherPssKb` | {'int': 4968} |
| `processes` | {'int': 4968} |
| `pssFallbackProcesses` | {'int': 4968} |
| `pssShmemKb` | {'int': 4968} |
| `shmemKb` | {'int': 4968} |
| `systemdProcesses` | {'int': 4968} |
| `systemdPssKb` | {'int': 4968} |
| `tmpfsDevShmKb` | {'int': 4968} |
| `tmpfsOtherKb` | {'int': 4968} |
| `tmpfsRunKb` | {'int': 4968} |
| `tmpfsRunUserKb` | {'int': 4968} |
| `tmpfsTailnetKb` | {'int': 4968} |
| `tmpfsTotalUsedKb` | {'int': 4968} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4968} |
| `boundedLogPssKb` | {'int': 4968} |
| `boxNodeOtherPssKb` | {'int': 4968} |
| `boxSystemPssKb` | {'int': 4968} |
| `cookiePersistPssKb` | {'int': 4968} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4968} |
| `desktopOtherPssKb` | {'int': 4968} |
| `egressTunnelPssKb` | {'int': 4968} |
| `execDaemonPrimaryPssKb` | {'int': 4968} |
| `execDaemonWindowProcesses` | {'int': 4968} |
| `execDaemonWindowPssKb` | {'int': 4968} |
| `exitWatchPssKb` | {'int': 4968} |
| `kind` | {'str': 4968} |
| `memoryTuning` | {'bool': 4968} |
| `memoryWatchPssKb` | {'int': 4968} |
| `picomPssKb` | {'int': 4968} |
| `playwrightServerPssKb` | {'int': 4968} |
| `playwrightWorkerPssKb` | {'int': 4968} |
| `sandHostPssKb` | {'int': 4968} |
| `sessionSyncPssKb` | {'int': 4968} |
| `storeFusePssKb` | {'int': 4968} |
| `supervisorPssKb` | {'int': 4968} |
| `systemdJournaldPssKb` | {'int': 4968} |
| `systemdOtherPssKb` | {'int': 4968} |
| `trustAnchorsPssKb` | {'int': 4968} |
| `uaGovernorPssKb` | {'int': 4968} |
| `unrecognizedNodeProcesses` | {'int': 4968} |
| `unrecognizedNodePssKb` | {'int': 4968} |
| `unrecognizedOtherPssKb` | {'int': 4968} |
| `webBotAuthPssKb` | {'int': 4968} |
| `websockifyPssKb` | {'int': 4968} |
| `windowRouterPssKb` | {'int': 4968} |
| `x11vncPssKb` | {'int': 4968} |
| `xfcePanelPssKb` | {'int': 4968} |
| `xfwm4PssKb` | {'int': 4968} |
| `xvfbPssKb` | {'int': 4968} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1055} |
| `kind` | {'str': 1055} |
| `source` | {'str': 1055} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4968 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
