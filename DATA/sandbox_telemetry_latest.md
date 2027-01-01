# sandbox_telemetry_parse — 2027-01-01 07:55:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5898479 lines=8422
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3805 |
| `process_role_sample` | 3805 |
| `store_fuse_start` | 800 |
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
| `chromeBrowserPssKb` | {'int': 3805} |
| `chromeGpuPssKb` | {'int': 3805} |
| `chromeOtherPssKb` | {'int': 3805} |
| `chromeProcesses` | {'int': 3805} |
| `chromeProfiles` | {'int': 3805} |
| `chromeRendererMaxPssKb` | {'int': 3805} |
| `chromeRendererPssKb` | {'int': 3805} |
| `chromeRenderers` | {'int': 3805} |
| `chromeTabs` | {'int': 3805} |
| `chromeTabsProbedProfiles` | {'int': 3805} |
| `chromeUtilityPssKb` | {'int': 3805} |
| `desktopPssKb` | {'int': 3805} |
| `hostPssKb` | {'int': 3805} |
| `initMode` | {'str': 3805} |
| `kind` | {'str': 3805} |
| `memAvailableKb` | {'int': 3805} |
| `memTotalKb` | {'int': 3805} |
| `memoryTuning` | {'bool': 3805} |
| `otherPssKb` | {'int': 3805} |
| `processes` | {'int': 3805} |
| `pssFallbackProcesses` | {'int': 3805} |
| `pssShmemKb` | {'int': 3805} |
| `shmemKb` | {'int': 3805} |
| `systemdProcesses` | {'int': 3805} |
| `systemdPssKb` | {'int': 3805} |
| `tmpfsDevShmKb` | {'int': 3805} |
| `tmpfsOtherKb` | {'int': 3805} |
| `tmpfsRunKb` | {'int': 3805} |
| `tmpfsRunUserKb` | {'int': 3805} |
| `tmpfsTailnetKb` | {'int': 3805} |
| `tmpfsTotalUsedKb` | {'int': 3805} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3805} |
| `boundedLogPssKb` | {'int': 3805} |
| `boxNodeOtherPssKb` | {'int': 3805} |
| `boxSystemPssKb` | {'int': 3805} |
| `cookiePersistPssKb` | {'int': 3805} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3805} |
| `desktopOtherPssKb` | {'int': 3805} |
| `egressTunnelPssKb` | {'int': 3805} |
| `execDaemonPrimaryPssKb` | {'int': 3805} |
| `execDaemonWindowProcesses` | {'int': 3805} |
| `execDaemonWindowPssKb` | {'int': 3805} |
| `exitWatchPssKb` | {'int': 3805} |
| `kind` | {'str': 3805} |
| `memoryTuning` | {'bool': 3805} |
| `memoryWatchPssKb` | {'int': 3805} |
| `picomPssKb` | {'int': 3805} |
| `playwrightServerPssKb` | {'int': 3805} |
| `playwrightWorkerPssKb` | {'int': 3805} |
| `sandHostPssKb` | {'int': 3805} |
| `sessionSyncPssKb` | {'int': 3805} |
| `storeFusePssKb` | {'int': 3805} |
| `supervisorPssKb` | {'int': 3805} |
| `systemdJournaldPssKb` | {'int': 3805} |
| `systemdOtherPssKb` | {'int': 3805} |
| `trustAnchorsPssKb` | {'int': 3805} |
| `uaGovernorPssKb` | {'int': 3805} |
| `unrecognizedNodeProcesses` | {'int': 3805} |
| `unrecognizedNodePssKb` | {'int': 3805} |
| `unrecognizedOtherPssKb` | {'int': 3805} |
| `webBotAuthPssKb` | {'int': 3805} |
| `websockifyPssKb` | {'int': 3805} |
| `windowRouterPssKb` | {'int': 3805} |
| `x11vncPssKb` | {'int': 3805} |
| `xfcePanelPssKb` | {'int': 3805} |
| `xfwm4PssKb` | {'int': 3805} |
| `xvfbPssKb` | {'int': 3805} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 800} |
| `kind` | {'str': 800} |
| `source` | {'str': 800} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3805 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
