# sandbox_telemetry_parse — 2027-01-01 07:52:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5896870 lines=8419
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3804 |
| `process_role_sample` | 3804 |
| `store_fuse_start` | 799 |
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
| `chromeBrowserPssKb` | {'int': 3804} |
| `chromeGpuPssKb` | {'int': 3804} |
| `chromeOtherPssKb` | {'int': 3804} |
| `chromeProcesses` | {'int': 3804} |
| `chromeProfiles` | {'int': 3804} |
| `chromeRendererMaxPssKb` | {'int': 3804} |
| `chromeRendererPssKb` | {'int': 3804} |
| `chromeRenderers` | {'int': 3804} |
| `chromeTabs` | {'int': 3804} |
| `chromeTabsProbedProfiles` | {'int': 3804} |
| `chromeUtilityPssKb` | {'int': 3804} |
| `desktopPssKb` | {'int': 3804} |
| `hostPssKb` | {'int': 3804} |
| `initMode` | {'str': 3804} |
| `kind` | {'str': 3804} |
| `memAvailableKb` | {'int': 3804} |
| `memTotalKb` | {'int': 3804} |
| `memoryTuning` | {'bool': 3804} |
| `otherPssKb` | {'int': 3804} |
| `processes` | {'int': 3804} |
| `pssFallbackProcesses` | {'int': 3804} |
| `pssShmemKb` | {'int': 3804} |
| `shmemKb` | {'int': 3804} |
| `systemdProcesses` | {'int': 3804} |
| `systemdPssKb` | {'int': 3804} |
| `tmpfsDevShmKb` | {'int': 3804} |
| `tmpfsOtherKb` | {'int': 3804} |
| `tmpfsRunKb` | {'int': 3804} |
| `tmpfsRunUserKb` | {'int': 3804} |
| `tmpfsTailnetKb` | {'int': 3804} |
| `tmpfsTotalUsedKb` | {'int': 3804} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3804} |
| `boundedLogPssKb` | {'int': 3804} |
| `boxNodeOtherPssKb` | {'int': 3804} |
| `boxSystemPssKb` | {'int': 3804} |
| `cookiePersistPssKb` | {'int': 3804} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3804} |
| `desktopOtherPssKb` | {'int': 3804} |
| `egressTunnelPssKb` | {'int': 3804} |
| `execDaemonPrimaryPssKb` | {'int': 3804} |
| `execDaemonWindowProcesses` | {'int': 3804} |
| `execDaemonWindowPssKb` | {'int': 3804} |
| `exitWatchPssKb` | {'int': 3804} |
| `kind` | {'str': 3804} |
| `memoryTuning` | {'bool': 3804} |
| `memoryWatchPssKb` | {'int': 3804} |
| `picomPssKb` | {'int': 3804} |
| `playwrightServerPssKb` | {'int': 3804} |
| `playwrightWorkerPssKb` | {'int': 3804} |
| `sandHostPssKb` | {'int': 3804} |
| `sessionSyncPssKb` | {'int': 3804} |
| `storeFusePssKb` | {'int': 3804} |
| `supervisorPssKb` | {'int': 3804} |
| `systemdJournaldPssKb` | {'int': 3804} |
| `systemdOtherPssKb` | {'int': 3804} |
| `trustAnchorsPssKb` | {'int': 3804} |
| `uaGovernorPssKb` | {'int': 3804} |
| `unrecognizedNodeProcesses` | {'int': 3804} |
| `unrecognizedNodePssKb` | {'int': 3804} |
| `unrecognizedOtherPssKb` | {'int': 3804} |
| `webBotAuthPssKb` | {'int': 3804} |
| `websockifyPssKb` | {'int': 3804} |
| `windowRouterPssKb` | {'int': 3804} |
| `x11vncPssKb` | {'int': 3804} |
| `xfcePanelPssKb` | {'int': 3804} |
| `xfwm4PssKb` | {'int': 3804} |
| `xvfbPssKb` | {'int': 3804} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 799} |
| `kind` | {'str': 799} |
| `source` | {'str': 799} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3804 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
