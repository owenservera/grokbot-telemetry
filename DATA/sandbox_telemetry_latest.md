# sandbox_telemetry_parse — 2026-12-29 13:55:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1576427 lines=2249
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1017 |
| `process_role_sample` | 1017 |
| `store_fuse_start` | 207 |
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
| `chromeBrowserPssKb` | {'int': 1017} |
| `chromeGpuPssKb` | {'int': 1017} |
| `chromeOtherPssKb` | {'int': 1017} |
| `chromeProcesses` | {'int': 1017} |
| `chromeProfiles` | {'int': 1017} |
| `chromeRendererMaxPssKb` | {'int': 1017} |
| `chromeRendererPssKb` | {'int': 1017} |
| `chromeRenderers` | {'int': 1017} |
| `chromeTabs` | {'int': 1017} |
| `chromeTabsProbedProfiles` | {'int': 1017} |
| `chromeUtilityPssKb` | {'int': 1017} |
| `desktopPssKb` | {'int': 1017} |
| `hostPssKb` | {'int': 1017} |
| `initMode` | {'str': 1017} |
| `kind` | {'str': 1017} |
| `memAvailableKb` | {'int': 1017} |
| `memTotalKb` | {'int': 1017} |
| `memoryTuning` | {'bool': 1017} |
| `otherPssKb` | {'int': 1017} |
| `processes` | {'int': 1017} |
| `pssFallbackProcesses` | {'int': 1017} |
| `pssShmemKb` | {'int': 1017} |
| `shmemKb` | {'int': 1017} |
| `systemdProcesses` | {'int': 1017} |
| `systemdPssKb` | {'int': 1017} |
| `tmpfsDevShmKb` | {'int': 1017} |
| `tmpfsOtherKb` | {'int': 1017} |
| `tmpfsRunKb` | {'int': 1017} |
| `tmpfsRunUserKb` | {'int': 1017} |
| `tmpfsTailnetKb` | {'int': 1017} |
| `tmpfsTotalUsedKb` | {'int': 1017} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1017} |
| `boundedLogPssKb` | {'int': 1017} |
| `boxNodeOtherPssKb` | {'int': 1017} |
| `boxSystemPssKb` | {'int': 1017} |
| `cookiePersistPssKb` | {'int': 1017} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1017} |
| `desktopOtherPssKb` | {'int': 1017} |
| `egressTunnelPssKb` | {'int': 1017} |
| `execDaemonPrimaryPssKb` | {'int': 1017} |
| `execDaemonWindowProcesses` | {'int': 1017} |
| `execDaemonWindowPssKb` | {'int': 1017} |
| `exitWatchPssKb` | {'int': 1017} |
| `kind` | {'str': 1017} |
| `memoryTuning` | {'bool': 1017} |
| `memoryWatchPssKb` | {'int': 1017} |
| `picomPssKb` | {'int': 1017} |
| `playwrightServerPssKb` | {'int': 1017} |
| `playwrightWorkerPssKb` | {'int': 1017} |
| `sandHostPssKb` | {'int': 1017} |
| `sessionSyncPssKb` | {'int': 1017} |
| `storeFusePssKb` | {'int': 1017} |
| `supervisorPssKb` | {'int': 1017} |
| `systemdJournaldPssKb` | {'int': 1017} |
| `systemdOtherPssKb` | {'int': 1017} |
| `trustAnchorsPssKb` | {'int': 1017} |
| `uaGovernorPssKb` | {'int': 1017} |
| `unrecognizedNodeProcesses` | {'int': 1017} |
| `unrecognizedNodePssKb` | {'int': 1017} |
| `unrecognizedOtherPssKb` | {'int': 1017} |
| `webBotAuthPssKb` | {'int': 1017} |
| `websockifyPssKb` | {'int': 1017} |
| `windowRouterPssKb` | {'int': 1017} |
| `x11vncPssKb` | {'int': 1017} |
| `xfcePanelPssKb` | {'int': 1017} |
| `xfwm4PssKb` | {'int': 1017} |
| `xvfbPssKb` | {'int': 1017} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 207} |
| `kind` | {'str': 207} |
| `source` | {'str': 207} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1017 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
