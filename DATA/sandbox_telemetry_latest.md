# sandbox_telemetry_parse — 2027-01-02 08:09:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7447781 lines=10642
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4804 |
| `process_role_sample` | 4804 |
| `store_fuse_start` | 1022 |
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
| `chromeBrowserPssKb` | {'int': 4804} |
| `chromeGpuPssKb` | {'int': 4804} |
| `chromeOtherPssKb` | {'int': 4804} |
| `chromeProcesses` | {'int': 4804} |
| `chromeProfiles` | {'int': 4804} |
| `chromeRendererMaxPssKb` | {'int': 4804} |
| `chromeRendererPssKb` | {'int': 4804} |
| `chromeRenderers` | {'int': 4804} |
| `chromeTabs` | {'int': 4804} |
| `chromeTabsProbedProfiles` | {'int': 4804} |
| `chromeUtilityPssKb` | {'int': 4804} |
| `desktopPssKb` | {'int': 4804} |
| `hostPssKb` | {'int': 4804} |
| `initMode` | {'str': 4804} |
| `kind` | {'str': 4804} |
| `memAvailableKb` | {'int': 4804} |
| `memTotalKb` | {'int': 4804} |
| `memoryTuning` | {'bool': 4804} |
| `otherPssKb` | {'int': 4804} |
| `processes` | {'int': 4804} |
| `pssFallbackProcesses` | {'int': 4804} |
| `pssShmemKb` | {'int': 4804} |
| `shmemKb` | {'int': 4804} |
| `systemdProcesses` | {'int': 4804} |
| `systemdPssKb` | {'int': 4804} |
| `tmpfsDevShmKb` | {'int': 4804} |
| `tmpfsOtherKb` | {'int': 4804} |
| `tmpfsRunKb` | {'int': 4804} |
| `tmpfsRunUserKb` | {'int': 4804} |
| `tmpfsTailnetKb` | {'int': 4804} |
| `tmpfsTotalUsedKb` | {'int': 4804} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4804} |
| `boundedLogPssKb` | {'int': 4804} |
| `boxNodeOtherPssKb` | {'int': 4804} |
| `boxSystemPssKb` | {'int': 4804} |
| `cookiePersistPssKb` | {'int': 4804} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4804} |
| `desktopOtherPssKb` | {'int': 4804} |
| `egressTunnelPssKb` | {'int': 4804} |
| `execDaemonPrimaryPssKb` | {'int': 4804} |
| `execDaemonWindowProcesses` | {'int': 4804} |
| `execDaemonWindowPssKb` | {'int': 4804} |
| `exitWatchPssKb` | {'int': 4804} |
| `kind` | {'str': 4804} |
| `memoryTuning` | {'bool': 4804} |
| `memoryWatchPssKb` | {'int': 4804} |
| `picomPssKb` | {'int': 4804} |
| `playwrightServerPssKb` | {'int': 4804} |
| `playwrightWorkerPssKb` | {'int': 4804} |
| `sandHostPssKb` | {'int': 4804} |
| `sessionSyncPssKb` | {'int': 4804} |
| `storeFusePssKb` | {'int': 4804} |
| `supervisorPssKb` | {'int': 4804} |
| `systemdJournaldPssKb` | {'int': 4804} |
| `systemdOtherPssKb` | {'int': 4804} |
| `trustAnchorsPssKb` | {'int': 4804} |
| `uaGovernorPssKb` | {'int': 4804} |
| `unrecognizedNodeProcesses` | {'int': 4804} |
| `unrecognizedNodePssKb` | {'int': 4804} |
| `unrecognizedOtherPssKb` | {'int': 4804} |
| `webBotAuthPssKb` | {'int': 4804} |
| `websockifyPssKb` | {'int': 4804} |
| `windowRouterPssKb` | {'int': 4804} |
| `x11vncPssKb` | {'int': 4804} |
| `xfcePanelPssKb` | {'int': 4804} |
| `xfwm4PssKb` | {'int': 4804} |
| `xvfbPssKb` | {'int': 4804} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1022} |
| `kind` | {'str': 1022} |
| `source` | {'str': 1022} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4804 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
