# sandbox_telemetry_parse — 2026-12-28 17:32:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=222085 lines=321
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 143 |
| `process_role_sample` | 143 |
| `store_fuse_start` | 27 |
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
| `chromeBrowserPssKb` | {'int': 143} |
| `chromeGpuPssKb` | {'int': 143} |
| `chromeOtherPssKb` | {'int': 143} |
| `chromeProcesses` | {'int': 143} |
| `chromeProfiles` | {'int': 143} |
| `chromeRendererMaxPssKb` | {'int': 143} |
| `chromeRendererPssKb` | {'int': 143} |
| `chromeRenderers` | {'int': 143} |
| `chromeTabs` | {'int': 143} |
| `chromeTabsProbedProfiles` | {'int': 143} |
| `chromeUtilityPssKb` | {'int': 143} |
| `desktopPssKb` | {'int': 143} |
| `hostPssKb` | {'int': 143} |
| `initMode` | {'str': 143} |
| `kind` | {'str': 143} |
| `memAvailableKb` | {'int': 143} |
| `memTotalKb` | {'int': 143} |
| `memoryTuning` | {'bool': 143} |
| `otherPssKb` | {'int': 143} |
| `processes` | {'int': 143} |
| `pssFallbackProcesses` | {'int': 143} |
| `pssShmemKb` | {'int': 143} |
| `shmemKb` | {'int': 143} |
| `systemdProcesses` | {'int': 143} |
| `systemdPssKb` | {'int': 143} |
| `tmpfsDevShmKb` | {'int': 143} |
| `tmpfsOtherKb` | {'int': 143} |
| `tmpfsRunKb` | {'int': 143} |
| `tmpfsRunUserKb` | {'int': 143} |
| `tmpfsTailnetKb` | {'int': 143} |
| `tmpfsTotalUsedKb` | {'int': 143} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 143} |
| `boundedLogPssKb` | {'int': 143} |
| `boxNodeOtherPssKb` | {'int': 143} |
| `boxSystemPssKb` | {'int': 143} |
| `cookiePersistPssKb` | {'int': 143} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 143} |
| `desktopOtherPssKb` | {'int': 143} |
| `egressTunnelPssKb` | {'int': 143} |
| `execDaemonPrimaryPssKb` | {'int': 143} |
| `execDaemonWindowProcesses` | {'int': 143} |
| `execDaemonWindowPssKb` | {'int': 143} |
| `exitWatchPssKb` | {'int': 143} |
| `kind` | {'str': 143} |
| `memoryTuning` | {'bool': 143} |
| `memoryWatchPssKb` | {'int': 143} |
| `picomPssKb` | {'int': 143} |
| `playwrightServerPssKb` | {'int': 143} |
| `playwrightWorkerPssKb` | {'int': 143} |
| `sandHostPssKb` | {'int': 143} |
| `sessionSyncPssKb` | {'int': 143} |
| `storeFusePssKb` | {'int': 143} |
| `supervisorPssKb` | {'int': 143} |
| `systemdJournaldPssKb` | {'int': 143} |
| `systemdOtherPssKb` | {'int': 143} |
| `trustAnchorsPssKb` | {'int': 143} |
| `uaGovernorPssKb` | {'int': 143} |
| `unrecognizedNodeProcesses` | {'int': 143} |
| `unrecognizedNodePssKb` | {'int': 143} |
| `unrecognizedOtherPssKb` | {'int': 143} |
| `webBotAuthPssKb` | {'int': 143} |
| `websockifyPssKb` | {'int': 143} |
| `windowRouterPssKb` | {'int': 143} |
| `x11vncPssKb` | {'int': 143} |
| `xfcePanelPssKb` | {'int': 143} |
| `xfwm4PssKb` | {'int': 143} |
| `xvfbPssKb` | {'int': 143} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 27} |
| `kind` | {'str': 27} |
| `source` | {'str': 27} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=143 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
