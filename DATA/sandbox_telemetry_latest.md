# sandbox_telemetry_parse — 2026-12-28 23:02:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=591141 lines=850
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 381 |
| `process_role_sample` | 381 |
| `store_fuse_start` | 80 |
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
| `chromeBrowserPssKb` | {'int': 381} |
| `chromeGpuPssKb` | {'int': 381} |
| `chromeOtherPssKb` | {'int': 381} |
| `chromeProcesses` | {'int': 381} |
| `chromeProfiles` | {'int': 381} |
| `chromeRendererMaxPssKb` | {'int': 381} |
| `chromeRendererPssKb` | {'int': 381} |
| `chromeRenderers` | {'int': 381} |
| `chromeTabs` | {'int': 381} |
| `chromeTabsProbedProfiles` | {'int': 381} |
| `chromeUtilityPssKb` | {'int': 381} |
| `desktopPssKb` | {'int': 381} |
| `hostPssKb` | {'int': 381} |
| `initMode` | {'str': 381} |
| `kind` | {'str': 381} |
| `memAvailableKb` | {'int': 381} |
| `memTotalKb` | {'int': 381} |
| `memoryTuning` | {'bool': 381} |
| `otherPssKb` | {'int': 381} |
| `processes` | {'int': 381} |
| `pssFallbackProcesses` | {'int': 381} |
| `pssShmemKb` | {'int': 381} |
| `shmemKb` | {'int': 381} |
| `systemdProcesses` | {'int': 381} |
| `systemdPssKb` | {'int': 381} |
| `tmpfsDevShmKb` | {'int': 381} |
| `tmpfsOtherKb` | {'int': 381} |
| `tmpfsRunKb` | {'int': 381} |
| `tmpfsRunUserKb` | {'int': 381} |
| `tmpfsTailnetKb` | {'int': 381} |
| `tmpfsTotalUsedKb` | {'int': 381} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 381} |
| `boundedLogPssKb` | {'int': 381} |
| `boxNodeOtherPssKb` | {'int': 381} |
| `boxSystemPssKb` | {'int': 381} |
| `cookiePersistPssKb` | {'int': 381} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 381} |
| `desktopOtherPssKb` | {'int': 381} |
| `egressTunnelPssKb` | {'int': 381} |
| `execDaemonPrimaryPssKb` | {'int': 381} |
| `execDaemonWindowProcesses` | {'int': 381} |
| `execDaemonWindowPssKb` | {'int': 381} |
| `exitWatchPssKb` | {'int': 381} |
| `kind` | {'str': 381} |
| `memoryTuning` | {'bool': 381} |
| `memoryWatchPssKb` | {'int': 381} |
| `picomPssKb` | {'int': 381} |
| `playwrightServerPssKb` | {'int': 381} |
| `playwrightWorkerPssKb` | {'int': 381} |
| `sandHostPssKb` | {'int': 381} |
| `sessionSyncPssKb` | {'int': 381} |
| `storeFusePssKb` | {'int': 381} |
| `supervisorPssKb` | {'int': 381} |
| `systemdJournaldPssKb` | {'int': 381} |
| `systemdOtherPssKb` | {'int': 381} |
| `trustAnchorsPssKb` | {'int': 381} |
| `uaGovernorPssKb` | {'int': 381} |
| `unrecognizedNodeProcesses` | {'int': 381} |
| `unrecognizedNodePssKb` | {'int': 381} |
| `unrecognizedOtherPssKb` | {'int': 381} |
| `webBotAuthPssKb` | {'int': 381} |
| `websockifyPssKb` | {'int': 381} |
| `windowRouterPssKb` | {'int': 381} |
| `x11vncPssKb` | {'int': 381} |
| `xfcePanelPssKb` | {'int': 381} |
| `xfwm4PssKb` | {'int': 381} |
| `xvfbPssKb` | {'int': 381} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 80} |
| `kind` | {'str': 80} |
| `source` | {'str': 80} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=381 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
