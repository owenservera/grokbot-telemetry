# sandbox_telemetry_parse — 2026-12-29 01:12:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=744540 lines=1066
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 480 |
| `process_role_sample` | 480 |
| `store_fuse_start` | 98 |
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
| `chromeBrowserPssKb` | {'int': 480} |
| `chromeGpuPssKb` | {'int': 480} |
| `chromeOtherPssKb` | {'int': 480} |
| `chromeProcesses` | {'int': 480} |
| `chromeProfiles` | {'int': 480} |
| `chromeRendererMaxPssKb` | {'int': 480} |
| `chromeRendererPssKb` | {'int': 480} |
| `chromeRenderers` | {'int': 480} |
| `chromeTabs` | {'int': 480} |
| `chromeTabsProbedProfiles` | {'int': 480} |
| `chromeUtilityPssKb` | {'int': 480} |
| `desktopPssKb` | {'int': 480} |
| `hostPssKb` | {'int': 480} |
| `initMode` | {'str': 480} |
| `kind` | {'str': 480} |
| `memAvailableKb` | {'int': 480} |
| `memTotalKb` | {'int': 480} |
| `memoryTuning` | {'bool': 480} |
| `otherPssKb` | {'int': 480} |
| `processes` | {'int': 480} |
| `pssFallbackProcesses` | {'int': 480} |
| `pssShmemKb` | {'int': 480} |
| `shmemKb` | {'int': 480} |
| `systemdProcesses` | {'int': 480} |
| `systemdPssKb` | {'int': 480} |
| `tmpfsDevShmKb` | {'int': 480} |
| `tmpfsOtherKb` | {'int': 480} |
| `tmpfsRunKb` | {'int': 480} |
| `tmpfsRunUserKb` | {'int': 480} |
| `tmpfsTailnetKb` | {'int': 480} |
| `tmpfsTotalUsedKb` | {'int': 480} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 480} |
| `boundedLogPssKb` | {'int': 480} |
| `boxNodeOtherPssKb` | {'int': 480} |
| `boxSystemPssKb` | {'int': 480} |
| `cookiePersistPssKb` | {'int': 480} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 480} |
| `desktopOtherPssKb` | {'int': 480} |
| `egressTunnelPssKb` | {'int': 480} |
| `execDaemonPrimaryPssKb` | {'int': 480} |
| `execDaemonWindowProcesses` | {'int': 480} |
| `execDaemonWindowPssKb` | {'int': 480} |
| `exitWatchPssKb` | {'int': 480} |
| `kind` | {'str': 480} |
| `memoryTuning` | {'bool': 480} |
| `memoryWatchPssKb` | {'int': 480} |
| `picomPssKb` | {'int': 480} |
| `playwrightServerPssKb` | {'int': 480} |
| `playwrightWorkerPssKb` | {'int': 480} |
| `sandHostPssKb` | {'int': 480} |
| `sessionSyncPssKb` | {'int': 480} |
| `storeFusePssKb` | {'int': 480} |
| `supervisorPssKb` | {'int': 480} |
| `systemdJournaldPssKb` | {'int': 480} |
| `systemdOtherPssKb` | {'int': 480} |
| `trustAnchorsPssKb` | {'int': 480} |
| `uaGovernorPssKb` | {'int': 480} |
| `unrecognizedNodeProcesses` | {'int': 480} |
| `unrecognizedNodePssKb` | {'int': 480} |
| `unrecognizedOtherPssKb` | {'int': 480} |
| `webBotAuthPssKb` | {'int': 480} |
| `websockifyPssKb` | {'int': 480} |
| `windowRouterPssKb` | {'int': 480} |
| `x11vncPssKb` | {'int': 480} |
| `xfcePanelPssKb` | {'int': 480} |
| `xfwm4PssKb` | {'int': 480} |
| `xvfbPssKb` | {'int': 480} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 98} |
| `kind` | {'str': 98} |
| `source` | {'str': 98} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=480 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
