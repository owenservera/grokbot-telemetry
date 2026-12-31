# sandbox_telemetry_parse — 2026-12-31 06:04:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4236521 lines=6028
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2734 |
| `process_role_sample` | 2734 |
| `store_fuse_start` | 548 |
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
| `chromeBrowserPssKb` | {'int': 2734} |
| `chromeGpuPssKb` | {'int': 2734} |
| `chromeOtherPssKb` | {'int': 2734} |
| `chromeProcesses` | {'int': 2734} |
| `chromeProfiles` | {'int': 2734} |
| `chromeRendererMaxPssKb` | {'int': 2734} |
| `chromeRendererPssKb` | {'int': 2734} |
| `chromeRenderers` | {'int': 2734} |
| `chromeTabs` | {'int': 2734} |
| `chromeTabsProbedProfiles` | {'int': 2734} |
| `chromeUtilityPssKb` | {'int': 2734} |
| `desktopPssKb` | {'int': 2734} |
| `hostPssKb` | {'int': 2734} |
| `initMode` | {'str': 2734} |
| `kind` | {'str': 2734} |
| `memAvailableKb` | {'int': 2734} |
| `memTotalKb` | {'int': 2734} |
| `memoryTuning` | {'bool': 2734} |
| `otherPssKb` | {'int': 2734} |
| `processes` | {'int': 2734} |
| `pssFallbackProcesses` | {'int': 2734} |
| `pssShmemKb` | {'int': 2734} |
| `shmemKb` | {'int': 2734} |
| `systemdProcesses` | {'int': 2734} |
| `systemdPssKb` | {'int': 2734} |
| `tmpfsDevShmKb` | {'int': 2734} |
| `tmpfsOtherKb` | {'int': 2734} |
| `tmpfsRunKb` | {'int': 2734} |
| `tmpfsRunUserKb` | {'int': 2734} |
| `tmpfsTailnetKb` | {'int': 2734} |
| `tmpfsTotalUsedKb` | {'int': 2734} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2734} |
| `boundedLogPssKb` | {'int': 2734} |
| `boxNodeOtherPssKb` | {'int': 2734} |
| `boxSystemPssKb` | {'int': 2734} |
| `cookiePersistPssKb` | {'int': 2734} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2734} |
| `desktopOtherPssKb` | {'int': 2734} |
| `egressTunnelPssKb` | {'int': 2734} |
| `execDaemonPrimaryPssKb` | {'int': 2734} |
| `execDaemonWindowProcesses` | {'int': 2734} |
| `execDaemonWindowPssKb` | {'int': 2734} |
| `exitWatchPssKb` | {'int': 2734} |
| `kind` | {'str': 2734} |
| `memoryTuning` | {'bool': 2734} |
| `memoryWatchPssKb` | {'int': 2734} |
| `picomPssKb` | {'int': 2734} |
| `playwrightServerPssKb` | {'int': 2734} |
| `playwrightWorkerPssKb` | {'int': 2734} |
| `sandHostPssKb` | {'int': 2734} |
| `sessionSyncPssKb` | {'int': 2734} |
| `storeFusePssKb` | {'int': 2734} |
| `supervisorPssKb` | {'int': 2734} |
| `systemdJournaldPssKb` | {'int': 2734} |
| `systemdOtherPssKb` | {'int': 2734} |
| `trustAnchorsPssKb` | {'int': 2734} |
| `uaGovernorPssKb` | {'int': 2734} |
| `unrecognizedNodeProcesses` | {'int': 2734} |
| `unrecognizedNodePssKb` | {'int': 2734} |
| `unrecognizedOtherPssKb` | {'int': 2734} |
| `webBotAuthPssKb` | {'int': 2734} |
| `websockifyPssKb` | {'int': 2734} |
| `windowRouterPssKb` | {'int': 2734} |
| `x11vncPssKb` | {'int': 2734} |
| `xfcePanelPssKb` | {'int': 2734} |
| `xfwm4PssKb` | {'int': 2734} |
| `xvfbPssKb` | {'int': 2734} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 548} |
| `kind` | {'str': 548} |
| `source` | {'str': 548} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2734 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
