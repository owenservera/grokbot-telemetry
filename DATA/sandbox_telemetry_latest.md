# sandbox_telemetry_parse — 2027-01-01 23:41:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6891387 lines=9850
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4445 |
| `process_role_sample` | 4445 |
| `store_fuse_start` | 948 |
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
| `chromeBrowserPssKb` | {'int': 4445} |
| `chromeGpuPssKb` | {'int': 4445} |
| `chromeOtherPssKb` | {'int': 4445} |
| `chromeProcesses` | {'int': 4445} |
| `chromeProfiles` | {'int': 4445} |
| `chromeRendererMaxPssKb` | {'int': 4445} |
| `chromeRendererPssKb` | {'int': 4445} |
| `chromeRenderers` | {'int': 4445} |
| `chromeTabs` | {'int': 4445} |
| `chromeTabsProbedProfiles` | {'int': 4445} |
| `chromeUtilityPssKb` | {'int': 4445} |
| `desktopPssKb` | {'int': 4445} |
| `hostPssKb` | {'int': 4445} |
| `initMode` | {'str': 4445} |
| `kind` | {'str': 4445} |
| `memAvailableKb` | {'int': 4445} |
| `memTotalKb` | {'int': 4445} |
| `memoryTuning` | {'bool': 4445} |
| `otherPssKb` | {'int': 4445} |
| `processes` | {'int': 4445} |
| `pssFallbackProcesses` | {'int': 4445} |
| `pssShmemKb` | {'int': 4445} |
| `shmemKb` | {'int': 4445} |
| `systemdProcesses` | {'int': 4445} |
| `systemdPssKb` | {'int': 4445} |
| `tmpfsDevShmKb` | {'int': 4445} |
| `tmpfsOtherKb` | {'int': 4445} |
| `tmpfsRunKb` | {'int': 4445} |
| `tmpfsRunUserKb` | {'int': 4445} |
| `tmpfsTailnetKb` | {'int': 4445} |
| `tmpfsTotalUsedKb` | {'int': 4445} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4445} |
| `boundedLogPssKb` | {'int': 4445} |
| `boxNodeOtherPssKb` | {'int': 4445} |
| `boxSystemPssKb` | {'int': 4445} |
| `cookiePersistPssKb` | {'int': 4445} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4445} |
| `desktopOtherPssKb` | {'int': 4445} |
| `egressTunnelPssKb` | {'int': 4445} |
| `execDaemonPrimaryPssKb` | {'int': 4445} |
| `execDaemonWindowProcesses` | {'int': 4445} |
| `execDaemonWindowPssKb` | {'int': 4445} |
| `exitWatchPssKb` | {'int': 4445} |
| `kind` | {'str': 4445} |
| `memoryTuning` | {'bool': 4445} |
| `memoryWatchPssKb` | {'int': 4445} |
| `picomPssKb` | {'int': 4445} |
| `playwrightServerPssKb` | {'int': 4445} |
| `playwrightWorkerPssKb` | {'int': 4445} |
| `sandHostPssKb` | {'int': 4445} |
| `sessionSyncPssKb` | {'int': 4445} |
| `storeFusePssKb` | {'int': 4445} |
| `supervisorPssKb` | {'int': 4445} |
| `systemdJournaldPssKb` | {'int': 4445} |
| `systemdOtherPssKb` | {'int': 4445} |
| `trustAnchorsPssKb` | {'int': 4445} |
| `uaGovernorPssKb` | {'int': 4445} |
| `unrecognizedNodeProcesses` | {'int': 4445} |
| `unrecognizedNodePssKb` | {'int': 4445} |
| `unrecognizedOtherPssKb` | {'int': 4445} |
| `webBotAuthPssKb` | {'int': 4445} |
| `websockifyPssKb` | {'int': 4445} |
| `windowRouterPssKb` | {'int': 4445} |
| `x11vncPssKb` | {'int': 4445} |
| `xfcePanelPssKb` | {'int': 4445} |
| `xfwm4PssKb` | {'int': 4445} |
| `xvfbPssKb` | {'int': 4445} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 948} |
| `kind` | {'str': 948} |
| `source` | {'str': 948} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4445 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
