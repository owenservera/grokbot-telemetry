# sandbox_telemetry_parse — 2026-12-30 13:07:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3138360 lines=4453
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2026 |
| `process_role_sample` | 2026 |
| `store_fuse_start` | 393 |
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
| `chromeBrowserPssKb` | {'int': 2026} |
| `chromeGpuPssKb` | {'int': 2026} |
| `chromeOtherPssKb` | {'int': 2026} |
| `chromeProcesses` | {'int': 2026} |
| `chromeProfiles` | {'int': 2026} |
| `chromeRendererMaxPssKb` | {'int': 2026} |
| `chromeRendererPssKb` | {'int': 2026} |
| `chromeRenderers` | {'int': 2026} |
| `chromeTabs` | {'int': 2026} |
| `chromeTabsProbedProfiles` | {'int': 2026} |
| `chromeUtilityPssKb` | {'int': 2026} |
| `desktopPssKb` | {'int': 2026} |
| `hostPssKb` | {'int': 2026} |
| `initMode` | {'str': 2026} |
| `kind` | {'str': 2026} |
| `memAvailableKb` | {'int': 2026} |
| `memTotalKb` | {'int': 2026} |
| `memoryTuning` | {'bool': 2026} |
| `otherPssKb` | {'int': 2026} |
| `processes` | {'int': 2026} |
| `pssFallbackProcesses` | {'int': 2026} |
| `pssShmemKb` | {'int': 2026} |
| `shmemKb` | {'int': 2026} |
| `systemdProcesses` | {'int': 2026} |
| `systemdPssKb` | {'int': 2026} |
| `tmpfsDevShmKb` | {'int': 2026} |
| `tmpfsOtherKb` | {'int': 2026} |
| `tmpfsRunKb` | {'int': 2026} |
| `tmpfsRunUserKb` | {'int': 2026} |
| `tmpfsTailnetKb` | {'int': 2026} |
| `tmpfsTotalUsedKb` | {'int': 2026} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2026} |
| `boundedLogPssKb` | {'int': 2026} |
| `boxNodeOtherPssKb` | {'int': 2026} |
| `boxSystemPssKb` | {'int': 2026} |
| `cookiePersistPssKb` | {'int': 2026} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2026} |
| `desktopOtherPssKb` | {'int': 2026} |
| `egressTunnelPssKb` | {'int': 2026} |
| `execDaemonPrimaryPssKb` | {'int': 2026} |
| `execDaemonWindowProcesses` | {'int': 2026} |
| `execDaemonWindowPssKb` | {'int': 2026} |
| `exitWatchPssKb` | {'int': 2026} |
| `kind` | {'str': 2026} |
| `memoryTuning` | {'bool': 2026} |
| `memoryWatchPssKb` | {'int': 2026} |
| `picomPssKb` | {'int': 2026} |
| `playwrightServerPssKb` | {'int': 2026} |
| `playwrightWorkerPssKb` | {'int': 2026} |
| `sandHostPssKb` | {'int': 2026} |
| `sessionSyncPssKb` | {'int': 2026} |
| `storeFusePssKb` | {'int': 2026} |
| `supervisorPssKb` | {'int': 2026} |
| `systemdJournaldPssKb` | {'int': 2026} |
| `systemdOtherPssKb` | {'int': 2026} |
| `trustAnchorsPssKb` | {'int': 2026} |
| `uaGovernorPssKb` | {'int': 2026} |
| `unrecognizedNodeProcesses` | {'int': 2026} |
| `unrecognizedNodePssKb` | {'int': 2026} |
| `unrecognizedOtherPssKb` | {'int': 2026} |
| `webBotAuthPssKb` | {'int': 2026} |
| `websockifyPssKb` | {'int': 2026} |
| `windowRouterPssKb` | {'int': 2026} |
| `x11vncPssKb` | {'int': 2026} |
| `xfcePanelPssKb` | {'int': 2026} |
| `xfwm4PssKb` | {'int': 2026} |
| `xvfbPssKb` | {'int': 2026} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 393} |
| `kind` | {'str': 393} |
| `source` | {'str': 393} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2026 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
