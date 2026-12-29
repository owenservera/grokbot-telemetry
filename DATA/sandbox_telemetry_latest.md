# sandbox_telemetry_parse — 2026-12-29 11:05:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1404297 lines=2001
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 906 |
| `process_role_sample` | 906 |
| `store_fuse_start` | 181 |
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
| `chromeBrowserPssKb` | {'int': 906} |
| `chromeGpuPssKb` | {'int': 906} |
| `chromeOtherPssKb` | {'int': 906} |
| `chromeProcesses` | {'int': 906} |
| `chromeProfiles` | {'int': 906} |
| `chromeRendererMaxPssKb` | {'int': 906} |
| `chromeRendererPssKb` | {'int': 906} |
| `chromeRenderers` | {'int': 906} |
| `chromeTabs` | {'int': 906} |
| `chromeTabsProbedProfiles` | {'int': 906} |
| `chromeUtilityPssKb` | {'int': 906} |
| `desktopPssKb` | {'int': 906} |
| `hostPssKb` | {'int': 906} |
| `initMode` | {'str': 906} |
| `kind` | {'str': 906} |
| `memAvailableKb` | {'int': 906} |
| `memTotalKb` | {'int': 906} |
| `memoryTuning` | {'bool': 906} |
| `otherPssKb` | {'int': 906} |
| `processes` | {'int': 906} |
| `pssFallbackProcesses` | {'int': 906} |
| `pssShmemKb` | {'int': 906} |
| `shmemKb` | {'int': 906} |
| `systemdProcesses` | {'int': 906} |
| `systemdPssKb` | {'int': 906} |
| `tmpfsDevShmKb` | {'int': 906} |
| `tmpfsOtherKb` | {'int': 906} |
| `tmpfsRunKb` | {'int': 906} |
| `tmpfsRunUserKb` | {'int': 906} |
| `tmpfsTailnetKb` | {'int': 906} |
| `tmpfsTotalUsedKb` | {'int': 906} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 906} |
| `boundedLogPssKb` | {'int': 906} |
| `boxNodeOtherPssKb` | {'int': 906} |
| `boxSystemPssKb` | {'int': 906} |
| `cookiePersistPssKb` | {'int': 906} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 906} |
| `desktopOtherPssKb` | {'int': 906} |
| `egressTunnelPssKb` | {'int': 906} |
| `execDaemonPrimaryPssKb` | {'int': 906} |
| `execDaemonWindowProcesses` | {'int': 906} |
| `execDaemonWindowPssKb` | {'int': 906} |
| `exitWatchPssKb` | {'int': 906} |
| `kind` | {'str': 906} |
| `memoryTuning` | {'bool': 906} |
| `memoryWatchPssKb` | {'int': 906} |
| `picomPssKb` | {'int': 906} |
| `playwrightServerPssKb` | {'int': 906} |
| `playwrightWorkerPssKb` | {'int': 906} |
| `sandHostPssKb` | {'int': 906} |
| `sessionSyncPssKb` | {'int': 906} |
| `storeFusePssKb` | {'int': 906} |
| `supervisorPssKb` | {'int': 906} |
| `systemdJournaldPssKb` | {'int': 906} |
| `systemdOtherPssKb` | {'int': 906} |
| `trustAnchorsPssKb` | {'int': 906} |
| `uaGovernorPssKb` | {'int': 906} |
| `unrecognizedNodeProcesses` | {'int': 906} |
| `unrecognizedNodePssKb` | {'int': 906} |
| `unrecognizedOtherPssKb` | {'int': 906} |
| `webBotAuthPssKb` | {'int': 906} |
| `websockifyPssKb` | {'int': 906} |
| `windowRouterPssKb` | {'int': 906} |
| `x11vncPssKb` | {'int': 906} |
| `xfcePanelPssKb` | {'int': 906} |
| `xfwm4PssKb` | {'int': 906} |
| `xvfbPssKb` | {'int': 906} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 181} |
| `kind` | {'str': 181} |
| `source` | {'str': 181} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=906 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
