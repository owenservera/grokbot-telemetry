# sandbox_telemetry_parse — 2026-12-30 15:05:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3264019 lines=4633
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2107 |
| `process_role_sample` | 2107 |
| `store_fuse_start` | 411 |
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
| `chromeBrowserPssKb` | {'int': 2107} |
| `chromeGpuPssKb` | {'int': 2107} |
| `chromeOtherPssKb` | {'int': 2107} |
| `chromeProcesses` | {'int': 2107} |
| `chromeProfiles` | {'int': 2107} |
| `chromeRendererMaxPssKb` | {'int': 2107} |
| `chromeRendererPssKb` | {'int': 2107} |
| `chromeRenderers` | {'int': 2107} |
| `chromeTabs` | {'int': 2107} |
| `chromeTabsProbedProfiles` | {'int': 2107} |
| `chromeUtilityPssKb` | {'int': 2107} |
| `desktopPssKb` | {'int': 2107} |
| `hostPssKb` | {'int': 2107} |
| `initMode` | {'str': 2107} |
| `kind` | {'str': 2107} |
| `memAvailableKb` | {'int': 2107} |
| `memTotalKb` | {'int': 2107} |
| `memoryTuning` | {'bool': 2107} |
| `otherPssKb` | {'int': 2107} |
| `processes` | {'int': 2107} |
| `pssFallbackProcesses` | {'int': 2107} |
| `pssShmemKb` | {'int': 2107} |
| `shmemKb` | {'int': 2107} |
| `systemdProcesses` | {'int': 2107} |
| `systemdPssKb` | {'int': 2107} |
| `tmpfsDevShmKb` | {'int': 2107} |
| `tmpfsOtherKb` | {'int': 2107} |
| `tmpfsRunKb` | {'int': 2107} |
| `tmpfsRunUserKb` | {'int': 2107} |
| `tmpfsTailnetKb` | {'int': 2107} |
| `tmpfsTotalUsedKb` | {'int': 2107} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2107} |
| `boundedLogPssKb` | {'int': 2107} |
| `boxNodeOtherPssKb` | {'int': 2107} |
| `boxSystemPssKb` | {'int': 2107} |
| `cookiePersistPssKb` | {'int': 2107} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2107} |
| `desktopOtherPssKb` | {'int': 2107} |
| `egressTunnelPssKb` | {'int': 2107} |
| `execDaemonPrimaryPssKb` | {'int': 2107} |
| `execDaemonWindowProcesses` | {'int': 2107} |
| `execDaemonWindowPssKb` | {'int': 2107} |
| `exitWatchPssKb` | {'int': 2107} |
| `kind` | {'str': 2107} |
| `memoryTuning` | {'bool': 2107} |
| `memoryWatchPssKb` | {'int': 2107} |
| `picomPssKb` | {'int': 2107} |
| `playwrightServerPssKb` | {'int': 2107} |
| `playwrightWorkerPssKb` | {'int': 2107} |
| `sandHostPssKb` | {'int': 2107} |
| `sessionSyncPssKb` | {'int': 2107} |
| `storeFusePssKb` | {'int': 2107} |
| `supervisorPssKb` | {'int': 2107} |
| `systemdJournaldPssKb` | {'int': 2107} |
| `systemdOtherPssKb` | {'int': 2107} |
| `trustAnchorsPssKb` | {'int': 2107} |
| `uaGovernorPssKb` | {'int': 2107} |
| `unrecognizedNodeProcesses` | {'int': 2107} |
| `unrecognizedNodePssKb` | {'int': 2107} |
| `unrecognizedOtherPssKb` | {'int': 2107} |
| `webBotAuthPssKb` | {'int': 2107} |
| `websockifyPssKb` | {'int': 2107} |
| `windowRouterPssKb` | {'int': 2107} |
| `x11vncPssKb` | {'int': 2107} |
| `xfcePanelPssKb` | {'int': 2107} |
| `xfwm4PssKb` | {'int': 2107} |
| `xvfbPssKb` | {'int': 2107} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 411} |
| `kind` | {'str': 411} |
| `source` | {'str': 411} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2107 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
