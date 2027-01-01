# sandbox_telemetry_parse — 2027-01-01 11:11:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6104813 lines=8719
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3938 |
| `process_role_sample` | 3938 |
| `store_fuse_start` | 831 |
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
| `chromeBrowserPssKb` | {'int': 3938} |
| `chromeGpuPssKb` | {'int': 3938} |
| `chromeOtherPssKb` | {'int': 3938} |
| `chromeProcesses` | {'int': 3938} |
| `chromeProfiles` | {'int': 3938} |
| `chromeRendererMaxPssKb` | {'int': 3938} |
| `chromeRendererPssKb` | {'int': 3938} |
| `chromeRenderers` | {'int': 3938} |
| `chromeTabs` | {'int': 3938} |
| `chromeTabsProbedProfiles` | {'int': 3938} |
| `chromeUtilityPssKb` | {'int': 3938} |
| `desktopPssKb` | {'int': 3938} |
| `hostPssKb` | {'int': 3938} |
| `initMode` | {'str': 3938} |
| `kind` | {'str': 3938} |
| `memAvailableKb` | {'int': 3938} |
| `memTotalKb` | {'int': 3938} |
| `memoryTuning` | {'bool': 3938} |
| `otherPssKb` | {'int': 3938} |
| `processes` | {'int': 3938} |
| `pssFallbackProcesses` | {'int': 3938} |
| `pssShmemKb` | {'int': 3938} |
| `shmemKb` | {'int': 3938} |
| `systemdProcesses` | {'int': 3938} |
| `systemdPssKb` | {'int': 3938} |
| `tmpfsDevShmKb` | {'int': 3938} |
| `tmpfsOtherKb` | {'int': 3938} |
| `tmpfsRunKb` | {'int': 3938} |
| `tmpfsRunUserKb` | {'int': 3938} |
| `tmpfsTailnetKb` | {'int': 3938} |
| `tmpfsTotalUsedKb` | {'int': 3938} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3938} |
| `boundedLogPssKb` | {'int': 3938} |
| `boxNodeOtherPssKb` | {'int': 3938} |
| `boxSystemPssKb` | {'int': 3938} |
| `cookiePersistPssKb` | {'int': 3938} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3938} |
| `desktopOtherPssKb` | {'int': 3938} |
| `egressTunnelPssKb` | {'int': 3938} |
| `execDaemonPrimaryPssKb` | {'int': 3938} |
| `execDaemonWindowProcesses` | {'int': 3938} |
| `execDaemonWindowPssKb` | {'int': 3938} |
| `exitWatchPssKb` | {'int': 3938} |
| `kind` | {'str': 3938} |
| `memoryTuning` | {'bool': 3938} |
| `memoryWatchPssKb` | {'int': 3938} |
| `picomPssKb` | {'int': 3938} |
| `playwrightServerPssKb` | {'int': 3938} |
| `playwrightWorkerPssKb` | {'int': 3938} |
| `sandHostPssKb` | {'int': 3938} |
| `sessionSyncPssKb` | {'int': 3938} |
| `storeFusePssKb` | {'int': 3938} |
| `supervisorPssKb` | {'int': 3938} |
| `systemdJournaldPssKb` | {'int': 3938} |
| `systemdOtherPssKb` | {'int': 3938} |
| `trustAnchorsPssKb` | {'int': 3938} |
| `uaGovernorPssKb` | {'int': 3938} |
| `unrecognizedNodeProcesses` | {'int': 3938} |
| `unrecognizedNodePssKb` | {'int': 3938} |
| `unrecognizedOtherPssKb` | {'int': 3938} |
| `webBotAuthPssKb` | {'int': 3938} |
| `websockifyPssKb` | {'int': 3938} |
| `windowRouterPssKb` | {'int': 3938} |
| `x11vncPssKb` | {'int': 3938} |
| `xfcePanelPssKb` | {'int': 3938} |
| `xfwm4PssKb` | {'int': 3938} |
| `xvfbPssKb` | {'int': 3938} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 831} |
| `kind` | {'str': 831} |
| `source` | {'str': 831} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3938 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
