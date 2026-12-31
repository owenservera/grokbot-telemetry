# sandbox_telemetry_parse — 2026-12-31 08:42:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4399300 lines=6260
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2839 |
| `process_role_sample` | 2839 |
| `store_fuse_start` | 570 |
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
| `chromeBrowserPssKb` | {'int': 2839} |
| `chromeGpuPssKb` | {'int': 2839} |
| `chromeOtherPssKb` | {'int': 2839} |
| `chromeProcesses` | {'int': 2839} |
| `chromeProfiles` | {'int': 2839} |
| `chromeRendererMaxPssKb` | {'int': 2839} |
| `chromeRendererPssKb` | {'int': 2839} |
| `chromeRenderers` | {'int': 2839} |
| `chromeTabs` | {'int': 2839} |
| `chromeTabsProbedProfiles` | {'int': 2839} |
| `chromeUtilityPssKb` | {'int': 2839} |
| `desktopPssKb` | {'int': 2839} |
| `hostPssKb` | {'int': 2839} |
| `initMode` | {'str': 2839} |
| `kind` | {'str': 2839} |
| `memAvailableKb` | {'int': 2839} |
| `memTotalKb` | {'int': 2839} |
| `memoryTuning` | {'bool': 2839} |
| `otherPssKb` | {'int': 2839} |
| `processes` | {'int': 2839} |
| `pssFallbackProcesses` | {'int': 2839} |
| `pssShmemKb` | {'int': 2839} |
| `shmemKb` | {'int': 2839} |
| `systemdProcesses` | {'int': 2839} |
| `systemdPssKb` | {'int': 2839} |
| `tmpfsDevShmKb` | {'int': 2839} |
| `tmpfsOtherKb` | {'int': 2839} |
| `tmpfsRunKb` | {'int': 2839} |
| `tmpfsRunUserKb` | {'int': 2839} |
| `tmpfsTailnetKb` | {'int': 2839} |
| `tmpfsTotalUsedKb` | {'int': 2839} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2839} |
| `boundedLogPssKb` | {'int': 2839} |
| `boxNodeOtherPssKb` | {'int': 2839} |
| `boxSystemPssKb` | {'int': 2839} |
| `cookiePersistPssKb` | {'int': 2839} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2839} |
| `desktopOtherPssKb` | {'int': 2839} |
| `egressTunnelPssKb` | {'int': 2839} |
| `execDaemonPrimaryPssKb` | {'int': 2839} |
| `execDaemonWindowProcesses` | {'int': 2839} |
| `execDaemonWindowPssKb` | {'int': 2839} |
| `exitWatchPssKb` | {'int': 2839} |
| `kind` | {'str': 2839} |
| `memoryTuning` | {'bool': 2839} |
| `memoryWatchPssKb` | {'int': 2839} |
| `picomPssKb` | {'int': 2839} |
| `playwrightServerPssKb` | {'int': 2839} |
| `playwrightWorkerPssKb` | {'int': 2839} |
| `sandHostPssKb` | {'int': 2839} |
| `sessionSyncPssKb` | {'int': 2839} |
| `storeFusePssKb` | {'int': 2839} |
| `supervisorPssKb` | {'int': 2839} |
| `systemdJournaldPssKb` | {'int': 2839} |
| `systemdOtherPssKb` | {'int': 2839} |
| `trustAnchorsPssKb` | {'int': 2839} |
| `uaGovernorPssKb` | {'int': 2839} |
| `unrecognizedNodeProcesses` | {'int': 2839} |
| `unrecognizedNodePssKb` | {'int': 2839} |
| `unrecognizedOtherPssKb` | {'int': 2839} |
| `webBotAuthPssKb` | {'int': 2839} |
| `websockifyPssKb` | {'int': 2839} |
| `windowRouterPssKb` | {'int': 2839} |
| `x11vncPssKb` | {'int': 2839} |
| `xfcePanelPssKb` | {'int': 2839} |
| `xfwm4PssKb` | {'int': 2839} |
| `xvfbPssKb` | {'int': 2839} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 570} |
| `kind` | {'str': 570} |
| `source` | {'str': 570} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2839 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
