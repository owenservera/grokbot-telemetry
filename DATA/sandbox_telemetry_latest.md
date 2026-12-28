# sandbox_telemetry_parse — 2026-12-28 16:52:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=172520 lines=250
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 111 |
| `process_role_sample` | 111 |
| `store_fuse_start` | 20 |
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
| `chromeBrowserPssKb` | {'int': 111} |
| `chromeGpuPssKb` | {'int': 111} |
| `chromeOtherPssKb` | {'int': 111} |
| `chromeProcesses` | {'int': 111} |
| `chromeProfiles` | {'int': 111} |
| `chromeRendererMaxPssKb` | {'int': 111} |
| `chromeRendererPssKb` | {'int': 111} |
| `chromeRenderers` | {'int': 111} |
| `chromeTabs` | {'int': 111} |
| `chromeTabsProbedProfiles` | {'int': 111} |
| `chromeUtilityPssKb` | {'int': 111} |
| `desktopPssKb` | {'int': 111} |
| `hostPssKb` | {'int': 111} |
| `initMode` | {'str': 111} |
| `kind` | {'str': 111} |
| `memAvailableKb` | {'int': 111} |
| `memTotalKb` | {'int': 111} |
| `memoryTuning` | {'bool': 111} |
| `otherPssKb` | {'int': 111} |
| `processes` | {'int': 111} |
| `pssFallbackProcesses` | {'int': 111} |
| `pssShmemKb` | {'int': 111} |
| `shmemKb` | {'int': 111} |
| `systemdProcesses` | {'int': 111} |
| `systemdPssKb` | {'int': 111} |
| `tmpfsDevShmKb` | {'int': 111} |
| `tmpfsOtherKb` | {'int': 111} |
| `tmpfsRunKb` | {'int': 111} |
| `tmpfsRunUserKb` | {'int': 111} |
| `tmpfsTailnetKb` | {'int': 111} |
| `tmpfsTotalUsedKb` | {'int': 111} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 111} |
| `boundedLogPssKb` | {'int': 111} |
| `boxNodeOtherPssKb` | {'int': 111} |
| `boxSystemPssKb` | {'int': 111} |
| `cookiePersistPssKb` | {'int': 111} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 111} |
| `desktopOtherPssKb` | {'int': 111} |
| `egressTunnelPssKb` | {'int': 111} |
| `execDaemonPrimaryPssKb` | {'int': 111} |
| `execDaemonWindowProcesses` | {'int': 111} |
| `execDaemonWindowPssKb` | {'int': 111} |
| `exitWatchPssKb` | {'int': 111} |
| `kind` | {'str': 111} |
| `memoryTuning` | {'bool': 111} |
| `memoryWatchPssKb` | {'int': 111} |
| `picomPssKb` | {'int': 111} |
| `playwrightServerPssKb` | {'int': 111} |
| `playwrightWorkerPssKb` | {'int': 111} |
| `sandHostPssKb` | {'int': 111} |
| `sessionSyncPssKb` | {'int': 111} |
| `storeFusePssKb` | {'int': 111} |
| `supervisorPssKb` | {'int': 111} |
| `systemdJournaldPssKb` | {'int': 111} |
| `systemdOtherPssKb` | {'int': 111} |
| `trustAnchorsPssKb` | {'int': 111} |
| `uaGovernorPssKb` | {'int': 111} |
| `unrecognizedNodeProcesses` | {'int': 111} |
| `unrecognizedNodePssKb` | {'int': 111} |
| `unrecognizedOtherPssKb` | {'int': 111} |
| `webBotAuthPssKb` | {'int': 111} |
| `websockifyPssKb` | {'int': 111} |
| `windowRouterPssKb` | {'int': 111} |
| `x11vncPssKb` | {'int': 111} |
| `xfcePanelPssKb` | {'int': 111} |
| `xfwm4PssKb` | {'int': 111} |
| `xvfbPssKb` | {'int': 111} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 20} |
| `kind` | {'str': 20} |
| `source` | {'str': 20} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=111 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
