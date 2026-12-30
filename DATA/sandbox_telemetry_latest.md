# sandbox_telemetry_parse — 2026-12-30 04:01:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2519211 lines=3580
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1626 |
| `process_role_sample` | 1626 |
| `store_fuse_start` | 320 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1626} |
| `chromeGpuPssKb` | {'int': 1626} |
| `chromeOtherPssKb` | {'int': 1626} |
| `chromeProcesses` | {'int': 1626} |
| `chromeProfiles` | {'int': 1626} |
| `chromeRendererMaxPssKb` | {'int': 1626} |
| `chromeRendererPssKb` | {'int': 1626} |
| `chromeRenderers` | {'int': 1626} |
| `chromeTabs` | {'int': 1626} |
| `chromeTabsProbedProfiles` | {'int': 1626} |
| `chromeUtilityPssKb` | {'int': 1626} |
| `desktopPssKb` | {'int': 1626} |
| `hostPssKb` | {'int': 1626} |
| `initMode` | {'str': 1626} |
| `kind` | {'str': 1626} |
| `memAvailableKb` | {'int': 1626} |
| `memTotalKb` | {'int': 1626} |
| `memoryTuning` | {'bool': 1626} |
| `otherPssKb` | {'int': 1626} |
| `processes` | {'int': 1626} |
| `pssFallbackProcesses` | {'int': 1626} |
| `pssShmemKb` | {'int': 1626} |
| `shmemKb` | {'int': 1626} |
| `systemdProcesses` | {'int': 1626} |
| `systemdPssKb` | {'int': 1626} |
| `tmpfsDevShmKb` | {'int': 1626} |
| `tmpfsOtherKb` | {'int': 1626} |
| `tmpfsRunKb` | {'int': 1626} |
| `tmpfsRunUserKb` | {'int': 1626} |
| `tmpfsTailnetKb` | {'int': 1626} |
| `tmpfsTotalUsedKb` | {'int': 1626} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1626} |
| `boundedLogPssKb` | {'int': 1626} |
| `boxNodeOtherPssKb` | {'int': 1626} |
| `boxSystemPssKb` | {'int': 1626} |
| `cookiePersistPssKb` | {'int': 1626} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1626} |
| `desktopOtherPssKb` | {'int': 1626} |
| `egressTunnelPssKb` | {'int': 1626} |
| `execDaemonPrimaryPssKb` | {'int': 1626} |
| `execDaemonWindowProcesses` | {'int': 1626} |
| `execDaemonWindowPssKb` | {'int': 1626} |
| `exitWatchPssKb` | {'int': 1626} |
| `kind` | {'str': 1626} |
| `memoryTuning` | {'bool': 1626} |
| `memoryWatchPssKb` | {'int': 1626} |
| `picomPssKb` | {'int': 1626} |
| `playwrightServerPssKb` | {'int': 1626} |
| `playwrightWorkerPssKb` | {'int': 1626} |
| `sandHostPssKb` | {'int': 1626} |
| `sessionSyncPssKb` | {'int': 1626} |
| `storeFusePssKb` | {'int': 1626} |
| `supervisorPssKb` | {'int': 1626} |
| `systemdJournaldPssKb` | {'int': 1626} |
| `systemdOtherPssKb` | {'int': 1626} |
| `trustAnchorsPssKb` | {'int': 1626} |
| `uaGovernorPssKb` | {'int': 1626} |
| `unrecognizedNodeProcesses` | {'int': 1626} |
| `unrecognizedNodePssKb` | {'int': 1626} |
| `unrecognizedOtherPssKb` | {'int': 1626} |
| `webBotAuthPssKb` | {'int': 1626} |
| `websockifyPssKb` | {'int': 1626} |
| `windowRouterPssKb` | {'int': 1626} |
| `x11vncPssKb` | {'int': 1626} |
| `xfcePanelPssKb` | {'int': 1626} |
| `xfwm4PssKb` | {'int': 1626} |
| `xvfbPssKb` | {'int': 1626} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 320} |
| `kind` | {'str': 320} |
| `source` | {'str': 320} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1626 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
