# sandbox_telemetry_parse — 2027-01-02 00:16:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6922433 lines=9895
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4465 |
| `process_role_sample` | 4465 |
| `store_fuse_start` | 953 |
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
| `chromeBrowserPssKb` | {'int': 4465} |
| `chromeGpuPssKb` | {'int': 4465} |
| `chromeOtherPssKb` | {'int': 4465} |
| `chromeProcesses` | {'int': 4465} |
| `chromeProfiles` | {'int': 4465} |
| `chromeRendererMaxPssKb` | {'int': 4465} |
| `chromeRendererPssKb` | {'int': 4465} |
| `chromeRenderers` | {'int': 4465} |
| `chromeTabs` | {'int': 4465} |
| `chromeTabsProbedProfiles` | {'int': 4465} |
| `chromeUtilityPssKb` | {'int': 4465} |
| `desktopPssKb` | {'int': 4465} |
| `hostPssKb` | {'int': 4465} |
| `initMode` | {'str': 4465} |
| `kind` | {'str': 4465} |
| `memAvailableKb` | {'int': 4465} |
| `memTotalKb` | {'int': 4465} |
| `memoryTuning` | {'bool': 4465} |
| `otherPssKb` | {'int': 4465} |
| `processes` | {'int': 4465} |
| `pssFallbackProcesses` | {'int': 4465} |
| `pssShmemKb` | {'int': 4465} |
| `shmemKb` | {'int': 4465} |
| `systemdProcesses` | {'int': 4465} |
| `systemdPssKb` | {'int': 4465} |
| `tmpfsDevShmKb` | {'int': 4465} |
| `tmpfsOtherKb` | {'int': 4465} |
| `tmpfsRunKb` | {'int': 4465} |
| `tmpfsRunUserKb` | {'int': 4465} |
| `tmpfsTailnetKb` | {'int': 4465} |
| `tmpfsTotalUsedKb` | {'int': 4465} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4465} |
| `boundedLogPssKb` | {'int': 4465} |
| `boxNodeOtherPssKb` | {'int': 4465} |
| `boxSystemPssKb` | {'int': 4465} |
| `cookiePersistPssKb` | {'int': 4465} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4465} |
| `desktopOtherPssKb` | {'int': 4465} |
| `egressTunnelPssKb` | {'int': 4465} |
| `execDaemonPrimaryPssKb` | {'int': 4465} |
| `execDaemonWindowProcesses` | {'int': 4465} |
| `execDaemonWindowPssKb` | {'int': 4465} |
| `exitWatchPssKb` | {'int': 4465} |
| `kind` | {'str': 4465} |
| `memoryTuning` | {'bool': 4465} |
| `memoryWatchPssKb` | {'int': 4465} |
| `picomPssKb` | {'int': 4465} |
| `playwrightServerPssKb` | {'int': 4465} |
| `playwrightWorkerPssKb` | {'int': 4465} |
| `sandHostPssKb` | {'int': 4465} |
| `sessionSyncPssKb` | {'int': 4465} |
| `storeFusePssKb` | {'int': 4465} |
| `supervisorPssKb` | {'int': 4465} |
| `systemdJournaldPssKb` | {'int': 4465} |
| `systemdOtherPssKb` | {'int': 4465} |
| `trustAnchorsPssKb` | {'int': 4465} |
| `uaGovernorPssKb` | {'int': 4465} |
| `unrecognizedNodeProcesses` | {'int': 4465} |
| `unrecognizedNodePssKb` | {'int': 4465} |
| `unrecognizedOtherPssKb` | {'int': 4465} |
| `webBotAuthPssKb` | {'int': 4465} |
| `websockifyPssKb` | {'int': 4465} |
| `windowRouterPssKb` | {'int': 4465} |
| `x11vncPssKb` | {'int': 4465} |
| `xfcePanelPssKb` | {'int': 4465} |
| `xfwm4PssKb` | {'int': 4465} |
| `xvfbPssKb` | {'int': 4465} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 953} |
| `kind` | {'str': 953} |
| `source` | {'str': 953} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4465 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
