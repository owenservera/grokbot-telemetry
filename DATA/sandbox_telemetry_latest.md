# sandbox_telemetry_parse — 2026-12-31 02:31:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4004154 lines=5698
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2584 |
| `process_role_sample` | 2584 |
| `store_fuse_start` | 518 |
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
| `chromeBrowserPssKb` | {'int': 2584} |
| `chromeGpuPssKb` | {'int': 2584} |
| `chromeOtherPssKb` | {'int': 2584} |
| `chromeProcesses` | {'int': 2584} |
| `chromeProfiles` | {'int': 2584} |
| `chromeRendererMaxPssKb` | {'int': 2584} |
| `chromeRendererPssKb` | {'int': 2584} |
| `chromeRenderers` | {'int': 2584} |
| `chromeTabs` | {'int': 2584} |
| `chromeTabsProbedProfiles` | {'int': 2584} |
| `chromeUtilityPssKb` | {'int': 2584} |
| `desktopPssKb` | {'int': 2584} |
| `hostPssKb` | {'int': 2584} |
| `initMode` | {'str': 2584} |
| `kind` | {'str': 2584} |
| `memAvailableKb` | {'int': 2584} |
| `memTotalKb` | {'int': 2584} |
| `memoryTuning` | {'bool': 2584} |
| `otherPssKb` | {'int': 2584} |
| `processes` | {'int': 2584} |
| `pssFallbackProcesses` | {'int': 2584} |
| `pssShmemKb` | {'int': 2584} |
| `shmemKb` | {'int': 2584} |
| `systemdProcesses` | {'int': 2584} |
| `systemdPssKb` | {'int': 2584} |
| `tmpfsDevShmKb` | {'int': 2584} |
| `tmpfsOtherKb` | {'int': 2584} |
| `tmpfsRunKb` | {'int': 2584} |
| `tmpfsRunUserKb` | {'int': 2584} |
| `tmpfsTailnetKb` | {'int': 2584} |
| `tmpfsTotalUsedKb` | {'int': 2584} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2584} |
| `boundedLogPssKb` | {'int': 2584} |
| `boxNodeOtherPssKb` | {'int': 2584} |
| `boxSystemPssKb` | {'int': 2584} |
| `cookiePersistPssKb` | {'int': 2584} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2584} |
| `desktopOtherPssKb` | {'int': 2584} |
| `egressTunnelPssKb` | {'int': 2584} |
| `execDaemonPrimaryPssKb` | {'int': 2584} |
| `execDaemonWindowProcesses` | {'int': 2584} |
| `execDaemonWindowPssKb` | {'int': 2584} |
| `exitWatchPssKb` | {'int': 2584} |
| `kind` | {'str': 2584} |
| `memoryTuning` | {'bool': 2584} |
| `memoryWatchPssKb` | {'int': 2584} |
| `picomPssKb` | {'int': 2584} |
| `playwrightServerPssKb` | {'int': 2584} |
| `playwrightWorkerPssKb` | {'int': 2584} |
| `sandHostPssKb` | {'int': 2584} |
| `sessionSyncPssKb` | {'int': 2584} |
| `storeFusePssKb` | {'int': 2584} |
| `supervisorPssKb` | {'int': 2584} |
| `systemdJournaldPssKb` | {'int': 2584} |
| `systemdOtherPssKb` | {'int': 2584} |
| `trustAnchorsPssKb` | {'int': 2584} |
| `uaGovernorPssKb` | {'int': 2584} |
| `unrecognizedNodeProcesses` | {'int': 2584} |
| `unrecognizedNodePssKb` | {'int': 2584} |
| `unrecognizedOtherPssKb` | {'int': 2584} |
| `webBotAuthPssKb` | {'int': 2584} |
| `websockifyPssKb` | {'int': 2584} |
| `windowRouterPssKb` | {'int': 2584} |
| `x11vncPssKb` | {'int': 2584} |
| `xfcePanelPssKb` | {'int': 2584} |
| `xfwm4PssKb` | {'int': 2584} |
| `xvfbPssKb` | {'int': 2584} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 518} |
| `kind` | {'str': 518} |
| `source` | {'str': 518} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2584 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
