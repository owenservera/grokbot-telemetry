# sandbox_telemetry_parse — 2027-01-02 14:37:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7869576 lines=11245
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5076 |
| `process_role_sample` | 5076 |
| `store_fuse_start` | 1081 |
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
| `chromeBrowserPssKb` | {'int': 5076} |
| `chromeGpuPssKb` | {'int': 5076} |
| `chromeOtherPssKb` | {'int': 5076} |
| `chromeProcesses` | {'int': 5076} |
| `chromeProfiles` | {'int': 5076} |
| `chromeRendererMaxPssKb` | {'int': 5076} |
| `chromeRendererPssKb` | {'int': 5076} |
| `chromeRenderers` | {'int': 5076} |
| `chromeTabs` | {'int': 5076} |
| `chromeTabsProbedProfiles` | {'int': 5076} |
| `chromeUtilityPssKb` | {'int': 5076} |
| `desktopPssKb` | {'int': 5076} |
| `hostPssKb` | {'int': 5076} |
| `initMode` | {'str': 5076} |
| `kind` | {'str': 5076} |
| `memAvailableKb` | {'int': 5076} |
| `memTotalKb` | {'int': 5076} |
| `memoryTuning` | {'bool': 5076} |
| `otherPssKb` | {'int': 5076} |
| `processes` | {'int': 5076} |
| `pssFallbackProcesses` | {'int': 5076} |
| `pssShmemKb` | {'int': 5076} |
| `shmemKb` | {'int': 5076} |
| `systemdProcesses` | {'int': 5076} |
| `systemdPssKb` | {'int': 5076} |
| `tmpfsDevShmKb` | {'int': 5076} |
| `tmpfsOtherKb` | {'int': 5076} |
| `tmpfsRunKb` | {'int': 5076} |
| `tmpfsRunUserKb` | {'int': 5076} |
| `tmpfsTailnetKb` | {'int': 5076} |
| `tmpfsTotalUsedKb` | {'int': 5076} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5076} |
| `boundedLogPssKb` | {'int': 5076} |
| `boxNodeOtherPssKb` | {'int': 5076} |
| `boxSystemPssKb` | {'int': 5076} |
| `cookiePersistPssKb` | {'int': 5076} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5076} |
| `desktopOtherPssKb` | {'int': 5076} |
| `egressTunnelPssKb` | {'int': 5076} |
| `execDaemonPrimaryPssKb` | {'int': 5076} |
| `execDaemonWindowProcesses` | {'int': 5076} |
| `execDaemonWindowPssKb` | {'int': 5076} |
| `exitWatchPssKb` | {'int': 5076} |
| `kind` | {'str': 5076} |
| `memoryTuning` | {'bool': 5076} |
| `memoryWatchPssKb` | {'int': 5076} |
| `picomPssKb` | {'int': 5076} |
| `playwrightServerPssKb` | {'int': 5076} |
| `playwrightWorkerPssKb` | {'int': 5076} |
| `sandHostPssKb` | {'int': 5076} |
| `sessionSyncPssKb` | {'int': 5076} |
| `storeFusePssKb` | {'int': 5076} |
| `supervisorPssKb` | {'int': 5076} |
| `systemdJournaldPssKb` | {'int': 5076} |
| `systemdOtherPssKb` | {'int': 5076} |
| `trustAnchorsPssKb` | {'int': 5076} |
| `uaGovernorPssKb` | {'int': 5076} |
| `unrecognizedNodeProcesses` | {'int': 5076} |
| `unrecognizedNodePssKb` | {'int': 5076} |
| `unrecognizedOtherPssKb` | {'int': 5076} |
| `webBotAuthPssKb` | {'int': 5076} |
| `websockifyPssKb` | {'int': 5076} |
| `windowRouterPssKb` | {'int': 5076} |
| `x11vncPssKb` | {'int': 5076} |
| `xfcePanelPssKb` | {'int': 5076} |
| `xfwm4PssKb` | {'int': 5076} |
| `xvfbPssKb` | {'int': 5076} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1081} |
| `kind` | {'str': 1081} |
| `source` | {'str': 1081} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5076 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
