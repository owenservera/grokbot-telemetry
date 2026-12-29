# sandbox_telemetry_parse — 2026-12-29 17:01:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1791433 lines=2552
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1156 |
| `process_role_sample` | 1156 |
| `store_fuse_start` | 232 |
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
| `chromeBrowserPssKb` | {'int': 1156} |
| `chromeGpuPssKb` | {'int': 1156} |
| `chromeOtherPssKb` | {'int': 1156} |
| `chromeProcesses` | {'int': 1156} |
| `chromeProfiles` | {'int': 1156} |
| `chromeRendererMaxPssKb` | {'int': 1156} |
| `chromeRendererPssKb` | {'int': 1156} |
| `chromeRenderers` | {'int': 1156} |
| `chromeTabs` | {'int': 1156} |
| `chromeTabsProbedProfiles` | {'int': 1156} |
| `chromeUtilityPssKb` | {'int': 1156} |
| `desktopPssKb` | {'int': 1156} |
| `hostPssKb` | {'int': 1156} |
| `initMode` | {'str': 1156} |
| `kind` | {'str': 1156} |
| `memAvailableKb` | {'int': 1156} |
| `memTotalKb` | {'int': 1156} |
| `memoryTuning` | {'bool': 1156} |
| `otherPssKb` | {'int': 1156} |
| `processes` | {'int': 1156} |
| `pssFallbackProcesses` | {'int': 1156} |
| `pssShmemKb` | {'int': 1156} |
| `shmemKb` | {'int': 1156} |
| `systemdProcesses` | {'int': 1156} |
| `systemdPssKb` | {'int': 1156} |
| `tmpfsDevShmKb` | {'int': 1156} |
| `tmpfsOtherKb` | {'int': 1156} |
| `tmpfsRunKb` | {'int': 1156} |
| `tmpfsRunUserKb` | {'int': 1156} |
| `tmpfsTailnetKb` | {'int': 1156} |
| `tmpfsTotalUsedKb` | {'int': 1156} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1156} |
| `boundedLogPssKb` | {'int': 1156} |
| `boxNodeOtherPssKb` | {'int': 1156} |
| `boxSystemPssKb` | {'int': 1156} |
| `cookiePersistPssKb` | {'int': 1156} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1156} |
| `desktopOtherPssKb` | {'int': 1156} |
| `egressTunnelPssKb` | {'int': 1156} |
| `execDaemonPrimaryPssKb` | {'int': 1156} |
| `execDaemonWindowProcesses` | {'int': 1156} |
| `execDaemonWindowPssKb` | {'int': 1156} |
| `exitWatchPssKb` | {'int': 1156} |
| `kind` | {'str': 1156} |
| `memoryTuning` | {'bool': 1156} |
| `memoryWatchPssKb` | {'int': 1156} |
| `picomPssKb` | {'int': 1156} |
| `playwrightServerPssKb` | {'int': 1156} |
| `playwrightWorkerPssKb` | {'int': 1156} |
| `sandHostPssKb` | {'int': 1156} |
| `sessionSyncPssKb` | {'int': 1156} |
| `storeFusePssKb` | {'int': 1156} |
| `supervisorPssKb` | {'int': 1156} |
| `systemdJournaldPssKb` | {'int': 1156} |
| `systemdOtherPssKb` | {'int': 1156} |
| `trustAnchorsPssKb` | {'int': 1156} |
| `uaGovernorPssKb` | {'int': 1156} |
| `unrecognizedNodeProcesses` | {'int': 1156} |
| `unrecognizedNodePssKb` | {'int': 1156} |
| `unrecognizedOtherPssKb` | {'int': 1156} |
| `webBotAuthPssKb` | {'int': 1156} |
| `websockifyPssKb` | {'int': 1156} |
| `windowRouterPssKb` | {'int': 1156} |
| `x11vncPssKb` | {'int': 1156} |
| `xfcePanelPssKb` | {'int': 1156} |
| `xfwm4PssKb` | {'int': 1156} |
| `xvfbPssKb` | {'int': 1156} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 232} |
| `kind` | {'str': 232} |
| `source` | {'str': 232} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1156 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
