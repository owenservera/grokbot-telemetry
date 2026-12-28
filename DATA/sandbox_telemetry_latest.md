# sandbox_telemetry_parse — 2026-12-28 21:29:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=481083 lines=693
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 310 |
| `process_role_sample` | 310 |
| `store_fuse_start` | 65 |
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
| `chromeBrowserPssKb` | {'int': 310} |
| `chromeGpuPssKb` | {'int': 310} |
| `chromeOtherPssKb` | {'int': 310} |
| `chromeProcesses` | {'int': 310} |
| `chromeProfiles` | {'int': 310} |
| `chromeRendererMaxPssKb` | {'int': 310} |
| `chromeRendererPssKb` | {'int': 310} |
| `chromeRenderers` | {'int': 310} |
| `chromeTabs` | {'int': 310} |
| `chromeTabsProbedProfiles` | {'int': 310} |
| `chromeUtilityPssKb` | {'int': 310} |
| `desktopPssKb` | {'int': 310} |
| `hostPssKb` | {'int': 310} |
| `initMode` | {'str': 310} |
| `kind` | {'str': 310} |
| `memAvailableKb` | {'int': 310} |
| `memTotalKb` | {'int': 310} |
| `memoryTuning` | {'bool': 310} |
| `otherPssKb` | {'int': 310} |
| `processes` | {'int': 310} |
| `pssFallbackProcesses` | {'int': 310} |
| `pssShmemKb` | {'int': 310} |
| `shmemKb` | {'int': 310} |
| `systemdProcesses` | {'int': 310} |
| `systemdPssKb` | {'int': 310} |
| `tmpfsDevShmKb` | {'int': 310} |
| `tmpfsOtherKb` | {'int': 310} |
| `tmpfsRunKb` | {'int': 310} |
| `tmpfsRunUserKb` | {'int': 310} |
| `tmpfsTailnetKb` | {'int': 310} |
| `tmpfsTotalUsedKb` | {'int': 310} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 310} |
| `boundedLogPssKb` | {'int': 310} |
| `boxNodeOtherPssKb` | {'int': 310} |
| `boxSystemPssKb` | {'int': 310} |
| `cookiePersistPssKb` | {'int': 310} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 310} |
| `desktopOtherPssKb` | {'int': 310} |
| `egressTunnelPssKb` | {'int': 310} |
| `execDaemonPrimaryPssKb` | {'int': 310} |
| `execDaemonWindowProcesses` | {'int': 310} |
| `execDaemonWindowPssKb` | {'int': 310} |
| `exitWatchPssKb` | {'int': 310} |
| `kind` | {'str': 310} |
| `memoryTuning` | {'bool': 310} |
| `memoryWatchPssKb` | {'int': 310} |
| `picomPssKb` | {'int': 310} |
| `playwrightServerPssKb` | {'int': 310} |
| `playwrightWorkerPssKb` | {'int': 310} |
| `sandHostPssKb` | {'int': 310} |
| `sessionSyncPssKb` | {'int': 310} |
| `storeFusePssKb` | {'int': 310} |
| `supervisorPssKb` | {'int': 310} |
| `systemdJournaldPssKb` | {'int': 310} |
| `systemdOtherPssKb` | {'int': 310} |
| `trustAnchorsPssKb` | {'int': 310} |
| `uaGovernorPssKb` | {'int': 310} |
| `unrecognizedNodeProcesses` | {'int': 310} |
| `unrecognizedNodePssKb` | {'int': 310} |
| `unrecognizedOtherPssKb` | {'int': 310} |
| `webBotAuthPssKb` | {'int': 310} |
| `websockifyPssKb` | {'int': 310} |
| `windowRouterPssKb` | {'int': 310} |
| `x11vncPssKb` | {'int': 310} |
| `xfcePanelPssKb` | {'int': 310} |
| `xfwm4PssKb` | {'int': 310} |
| `xvfbPssKb` | {'int': 310} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 65} |
| `kind` | {'str': 65} |
| `source` | {'str': 65} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=310 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
