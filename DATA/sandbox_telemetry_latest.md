# sandbox_telemetry_parse — 2026-12-29 18:48:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1905968 lines=2713
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1230 |
| `process_role_sample` | 1230 |
| `store_fuse_start` | 245 |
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
| `chromeBrowserPssKb` | {'int': 1230} |
| `chromeGpuPssKb` | {'int': 1230} |
| `chromeOtherPssKb` | {'int': 1230} |
| `chromeProcesses` | {'int': 1230} |
| `chromeProfiles` | {'int': 1230} |
| `chromeRendererMaxPssKb` | {'int': 1230} |
| `chromeRendererPssKb` | {'int': 1230} |
| `chromeRenderers` | {'int': 1230} |
| `chromeTabs` | {'int': 1230} |
| `chromeTabsProbedProfiles` | {'int': 1230} |
| `chromeUtilityPssKb` | {'int': 1230} |
| `desktopPssKb` | {'int': 1230} |
| `hostPssKb` | {'int': 1230} |
| `initMode` | {'str': 1230} |
| `kind` | {'str': 1230} |
| `memAvailableKb` | {'int': 1230} |
| `memTotalKb` | {'int': 1230} |
| `memoryTuning` | {'bool': 1230} |
| `otherPssKb` | {'int': 1230} |
| `processes` | {'int': 1230} |
| `pssFallbackProcesses` | {'int': 1230} |
| `pssShmemKb` | {'int': 1230} |
| `shmemKb` | {'int': 1230} |
| `systemdProcesses` | {'int': 1230} |
| `systemdPssKb` | {'int': 1230} |
| `tmpfsDevShmKb` | {'int': 1230} |
| `tmpfsOtherKb` | {'int': 1230} |
| `tmpfsRunKb` | {'int': 1230} |
| `tmpfsRunUserKb` | {'int': 1230} |
| `tmpfsTailnetKb` | {'int': 1230} |
| `tmpfsTotalUsedKb` | {'int': 1230} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1230} |
| `boundedLogPssKb` | {'int': 1230} |
| `boxNodeOtherPssKb` | {'int': 1230} |
| `boxSystemPssKb` | {'int': 1230} |
| `cookiePersistPssKb` | {'int': 1230} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1230} |
| `desktopOtherPssKb` | {'int': 1230} |
| `egressTunnelPssKb` | {'int': 1230} |
| `execDaemonPrimaryPssKb` | {'int': 1230} |
| `execDaemonWindowProcesses` | {'int': 1230} |
| `execDaemonWindowPssKb` | {'int': 1230} |
| `exitWatchPssKb` | {'int': 1230} |
| `kind` | {'str': 1230} |
| `memoryTuning` | {'bool': 1230} |
| `memoryWatchPssKb` | {'int': 1230} |
| `picomPssKb` | {'int': 1230} |
| `playwrightServerPssKb` | {'int': 1230} |
| `playwrightWorkerPssKb` | {'int': 1230} |
| `sandHostPssKb` | {'int': 1230} |
| `sessionSyncPssKb` | {'int': 1230} |
| `storeFusePssKb` | {'int': 1230} |
| `supervisorPssKb` | {'int': 1230} |
| `systemdJournaldPssKb` | {'int': 1230} |
| `systemdOtherPssKb` | {'int': 1230} |
| `trustAnchorsPssKb` | {'int': 1230} |
| `uaGovernorPssKb` | {'int': 1230} |
| `unrecognizedNodeProcesses` | {'int': 1230} |
| `unrecognizedNodePssKb` | {'int': 1230} |
| `unrecognizedOtherPssKb` | {'int': 1230} |
| `webBotAuthPssKb` | {'int': 1230} |
| `websockifyPssKb` | {'int': 1230} |
| `windowRouterPssKb` | {'int': 1230} |
| `x11vncPssKb` | {'int': 1230} |
| `xfcePanelPssKb` | {'int': 1230} |
| `xfwm4PssKb` | {'int': 1230} |
| `xvfbPssKb` | {'int': 1230} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 245} |
| `kind` | {'str': 245} |
| `source` | {'str': 245} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1230 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
