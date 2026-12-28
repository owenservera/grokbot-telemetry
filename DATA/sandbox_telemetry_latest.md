# sandbox_telemetry_parse — 2026-12-28 17:05:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=187935 lines=271
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 121 |
| `process_role_sample` | 121 |
| `store_fuse_start` | 21 |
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
| `chromeBrowserPssKb` | {'int': 121} |
| `chromeGpuPssKb` | {'int': 121} |
| `chromeOtherPssKb` | {'int': 121} |
| `chromeProcesses` | {'int': 121} |
| `chromeProfiles` | {'int': 121} |
| `chromeRendererMaxPssKb` | {'int': 121} |
| `chromeRendererPssKb` | {'int': 121} |
| `chromeRenderers` | {'int': 121} |
| `chromeTabs` | {'int': 121} |
| `chromeTabsProbedProfiles` | {'int': 121} |
| `chromeUtilityPssKb` | {'int': 121} |
| `desktopPssKb` | {'int': 121} |
| `hostPssKb` | {'int': 121} |
| `initMode` | {'str': 121} |
| `kind` | {'str': 121} |
| `memAvailableKb` | {'int': 121} |
| `memTotalKb` | {'int': 121} |
| `memoryTuning` | {'bool': 121} |
| `otherPssKb` | {'int': 121} |
| `processes` | {'int': 121} |
| `pssFallbackProcesses` | {'int': 121} |
| `pssShmemKb` | {'int': 121} |
| `shmemKb` | {'int': 121} |
| `systemdProcesses` | {'int': 121} |
| `systemdPssKb` | {'int': 121} |
| `tmpfsDevShmKb` | {'int': 121} |
| `tmpfsOtherKb` | {'int': 121} |
| `tmpfsRunKb` | {'int': 121} |
| `tmpfsRunUserKb` | {'int': 121} |
| `tmpfsTailnetKb` | {'int': 121} |
| `tmpfsTotalUsedKb` | {'int': 121} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 121} |
| `boundedLogPssKb` | {'int': 121} |
| `boxNodeOtherPssKb` | {'int': 121} |
| `boxSystemPssKb` | {'int': 121} |
| `cookiePersistPssKb` | {'int': 121} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 121} |
| `desktopOtherPssKb` | {'int': 121} |
| `egressTunnelPssKb` | {'int': 121} |
| `execDaemonPrimaryPssKb` | {'int': 121} |
| `execDaemonWindowProcesses` | {'int': 121} |
| `execDaemonWindowPssKb` | {'int': 121} |
| `exitWatchPssKb` | {'int': 121} |
| `kind` | {'str': 121} |
| `memoryTuning` | {'bool': 121} |
| `memoryWatchPssKb` | {'int': 121} |
| `picomPssKb` | {'int': 121} |
| `playwrightServerPssKb` | {'int': 121} |
| `playwrightWorkerPssKb` | {'int': 121} |
| `sandHostPssKb` | {'int': 121} |
| `sessionSyncPssKb` | {'int': 121} |
| `storeFusePssKb` | {'int': 121} |
| `supervisorPssKb` | {'int': 121} |
| `systemdJournaldPssKb` | {'int': 121} |
| `systemdOtherPssKb` | {'int': 121} |
| `trustAnchorsPssKb` | {'int': 121} |
| `uaGovernorPssKb` | {'int': 121} |
| `unrecognizedNodeProcesses` | {'int': 121} |
| `unrecognizedNodePssKb` | {'int': 121} |
| `unrecognizedOtherPssKb` | {'int': 121} |
| `webBotAuthPssKb` | {'int': 121} |
| `websockifyPssKb` | {'int': 121} |
| `windowRouterPssKb` | {'int': 121} |
| `x11vncPssKb` | {'int': 121} |
| `xfcePanelPssKb` | {'int': 121} |
| `xfwm4PssKb` | {'int': 121} |
| `xvfbPssKb` | {'int': 121} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 21} |
| `kind` | {'str': 21} |
| `source` | {'str': 21} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=121 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
