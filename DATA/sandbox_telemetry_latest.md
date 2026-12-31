# sandbox_telemetry_parse — 2026-12-31 12:47:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4676696 lines=6655
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3018 |
| `process_role_sample` | 3018 |
| `store_fuse_start` | 607 |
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
| `chromeBrowserPssKb` | {'int': 3018} |
| `chromeGpuPssKb` | {'int': 3018} |
| `chromeOtherPssKb` | {'int': 3018} |
| `chromeProcesses` | {'int': 3018} |
| `chromeProfiles` | {'int': 3018} |
| `chromeRendererMaxPssKb` | {'int': 3018} |
| `chromeRendererPssKb` | {'int': 3018} |
| `chromeRenderers` | {'int': 3018} |
| `chromeTabs` | {'int': 3018} |
| `chromeTabsProbedProfiles` | {'int': 3018} |
| `chromeUtilityPssKb` | {'int': 3018} |
| `desktopPssKb` | {'int': 3018} |
| `hostPssKb` | {'int': 3018} |
| `initMode` | {'str': 3018} |
| `kind` | {'str': 3018} |
| `memAvailableKb` | {'int': 3018} |
| `memTotalKb` | {'int': 3018} |
| `memoryTuning` | {'bool': 3018} |
| `otherPssKb` | {'int': 3018} |
| `processes` | {'int': 3018} |
| `pssFallbackProcesses` | {'int': 3018} |
| `pssShmemKb` | {'int': 3018} |
| `shmemKb` | {'int': 3018} |
| `systemdProcesses` | {'int': 3018} |
| `systemdPssKb` | {'int': 3018} |
| `tmpfsDevShmKb` | {'int': 3018} |
| `tmpfsOtherKb` | {'int': 3018} |
| `tmpfsRunKb` | {'int': 3018} |
| `tmpfsRunUserKb` | {'int': 3018} |
| `tmpfsTailnetKb` | {'int': 3018} |
| `tmpfsTotalUsedKb` | {'int': 3018} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3018} |
| `boundedLogPssKb` | {'int': 3018} |
| `boxNodeOtherPssKb` | {'int': 3018} |
| `boxSystemPssKb` | {'int': 3018} |
| `cookiePersistPssKb` | {'int': 3018} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3018} |
| `desktopOtherPssKb` | {'int': 3018} |
| `egressTunnelPssKb` | {'int': 3018} |
| `execDaemonPrimaryPssKb` | {'int': 3018} |
| `execDaemonWindowProcesses` | {'int': 3018} |
| `execDaemonWindowPssKb` | {'int': 3018} |
| `exitWatchPssKb` | {'int': 3018} |
| `kind` | {'str': 3018} |
| `memoryTuning` | {'bool': 3018} |
| `memoryWatchPssKb` | {'int': 3018} |
| `picomPssKb` | {'int': 3018} |
| `playwrightServerPssKb` | {'int': 3018} |
| `playwrightWorkerPssKb` | {'int': 3018} |
| `sandHostPssKb` | {'int': 3018} |
| `sessionSyncPssKb` | {'int': 3018} |
| `storeFusePssKb` | {'int': 3018} |
| `supervisorPssKb` | {'int': 3018} |
| `systemdJournaldPssKb` | {'int': 3018} |
| `systemdOtherPssKb` | {'int': 3018} |
| `trustAnchorsPssKb` | {'int': 3018} |
| `uaGovernorPssKb` | {'int': 3018} |
| `unrecognizedNodeProcesses` | {'int': 3018} |
| `unrecognizedNodePssKb` | {'int': 3018} |
| `unrecognizedOtherPssKb` | {'int': 3018} |
| `webBotAuthPssKb` | {'int': 3018} |
| `websockifyPssKb` | {'int': 3018} |
| `windowRouterPssKb` | {'int': 3018} |
| `x11vncPssKb` | {'int': 3018} |
| `xfcePanelPssKb` | {'int': 3018} |
| `xfwm4PssKb` | {'int': 3018} |
| `xvfbPssKb` | {'int': 3018} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 607} |
| `kind` | {'str': 607} |
| `source` | {'str': 607} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3018 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
