# sandbox_telemetry_parse — 2027-01-02 15:30:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7922220 lines=11319
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5110 |
| `process_role_sample` | 5110 |
| `store_fuse_start` | 1087 |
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
| `chromeBrowserPssKb` | {'int': 5110} |
| `chromeGpuPssKb` | {'int': 5110} |
| `chromeOtherPssKb` | {'int': 5110} |
| `chromeProcesses` | {'int': 5110} |
| `chromeProfiles` | {'int': 5110} |
| `chromeRendererMaxPssKb` | {'int': 5110} |
| `chromeRendererPssKb` | {'int': 5110} |
| `chromeRenderers` | {'int': 5110} |
| `chromeTabs` | {'int': 5110} |
| `chromeTabsProbedProfiles` | {'int': 5110} |
| `chromeUtilityPssKb` | {'int': 5110} |
| `desktopPssKb` | {'int': 5110} |
| `hostPssKb` | {'int': 5110} |
| `initMode` | {'str': 5110} |
| `kind` | {'str': 5110} |
| `memAvailableKb` | {'int': 5110} |
| `memTotalKb` | {'int': 5110} |
| `memoryTuning` | {'bool': 5110} |
| `otherPssKb` | {'int': 5110} |
| `processes` | {'int': 5110} |
| `pssFallbackProcesses` | {'int': 5110} |
| `pssShmemKb` | {'int': 5110} |
| `shmemKb` | {'int': 5110} |
| `systemdProcesses` | {'int': 5110} |
| `systemdPssKb` | {'int': 5110} |
| `tmpfsDevShmKb` | {'int': 5110} |
| `tmpfsOtherKb` | {'int': 5110} |
| `tmpfsRunKb` | {'int': 5110} |
| `tmpfsRunUserKb` | {'int': 5110} |
| `tmpfsTailnetKb` | {'int': 5110} |
| `tmpfsTotalUsedKb` | {'int': 5110} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5110} |
| `boundedLogPssKb` | {'int': 5110} |
| `boxNodeOtherPssKb` | {'int': 5110} |
| `boxSystemPssKb` | {'int': 5110} |
| `cookiePersistPssKb` | {'int': 5110} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5110} |
| `desktopOtherPssKb` | {'int': 5110} |
| `egressTunnelPssKb` | {'int': 5110} |
| `execDaemonPrimaryPssKb` | {'int': 5110} |
| `execDaemonWindowProcesses` | {'int': 5110} |
| `execDaemonWindowPssKb` | {'int': 5110} |
| `exitWatchPssKb` | {'int': 5110} |
| `kind` | {'str': 5110} |
| `memoryTuning` | {'bool': 5110} |
| `memoryWatchPssKb` | {'int': 5110} |
| `picomPssKb` | {'int': 5110} |
| `playwrightServerPssKb` | {'int': 5110} |
| `playwrightWorkerPssKb` | {'int': 5110} |
| `sandHostPssKb` | {'int': 5110} |
| `sessionSyncPssKb` | {'int': 5110} |
| `storeFusePssKb` | {'int': 5110} |
| `supervisorPssKb` | {'int': 5110} |
| `systemdJournaldPssKb` | {'int': 5110} |
| `systemdOtherPssKb` | {'int': 5110} |
| `trustAnchorsPssKb` | {'int': 5110} |
| `uaGovernorPssKb` | {'int': 5110} |
| `unrecognizedNodeProcesses` | {'int': 5110} |
| `unrecognizedNodePssKb` | {'int': 5110} |
| `unrecognizedOtherPssKb` | {'int': 5110} |
| `webBotAuthPssKb` | {'int': 5110} |
| `websockifyPssKb` | {'int': 5110} |
| `windowRouterPssKb` | {'int': 5110} |
| `x11vncPssKb` | {'int': 5110} |
| `xfcePanelPssKb` | {'int': 5110} |
| `xfwm4PssKb` | {'int': 5110} |
| `xvfbPssKb` | {'int': 5110} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1087} |
| `kind` | {'str': 1087} |
| `source` | {'str': 1087} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5110 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
