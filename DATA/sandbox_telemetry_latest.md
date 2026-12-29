# sandbox_telemetry_parse — 2026-12-29 16:16:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1729753 lines=2468
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1116 |
| `process_role_sample` | 1116 |
| `store_fuse_start` | 228 |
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
| `chromeBrowserPssKb` | {'int': 1116} |
| `chromeGpuPssKb` | {'int': 1116} |
| `chromeOtherPssKb` | {'int': 1116} |
| `chromeProcesses` | {'int': 1116} |
| `chromeProfiles` | {'int': 1116} |
| `chromeRendererMaxPssKb` | {'int': 1116} |
| `chromeRendererPssKb` | {'int': 1116} |
| `chromeRenderers` | {'int': 1116} |
| `chromeTabs` | {'int': 1116} |
| `chromeTabsProbedProfiles` | {'int': 1116} |
| `chromeUtilityPssKb` | {'int': 1116} |
| `desktopPssKb` | {'int': 1116} |
| `hostPssKb` | {'int': 1116} |
| `initMode` | {'str': 1116} |
| `kind` | {'str': 1116} |
| `memAvailableKb` | {'int': 1116} |
| `memTotalKb` | {'int': 1116} |
| `memoryTuning` | {'bool': 1116} |
| `otherPssKb` | {'int': 1116} |
| `processes` | {'int': 1116} |
| `pssFallbackProcesses` | {'int': 1116} |
| `pssShmemKb` | {'int': 1116} |
| `shmemKb` | {'int': 1116} |
| `systemdProcesses` | {'int': 1116} |
| `systemdPssKb` | {'int': 1116} |
| `tmpfsDevShmKb` | {'int': 1116} |
| `tmpfsOtherKb` | {'int': 1116} |
| `tmpfsRunKb` | {'int': 1116} |
| `tmpfsRunUserKb` | {'int': 1116} |
| `tmpfsTailnetKb` | {'int': 1116} |
| `tmpfsTotalUsedKb` | {'int': 1116} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1116} |
| `boundedLogPssKb` | {'int': 1116} |
| `boxNodeOtherPssKb` | {'int': 1116} |
| `boxSystemPssKb` | {'int': 1116} |
| `cookiePersistPssKb` | {'int': 1116} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1116} |
| `desktopOtherPssKb` | {'int': 1116} |
| `egressTunnelPssKb` | {'int': 1116} |
| `execDaemonPrimaryPssKb` | {'int': 1116} |
| `execDaemonWindowProcesses` | {'int': 1116} |
| `execDaemonWindowPssKb` | {'int': 1116} |
| `exitWatchPssKb` | {'int': 1116} |
| `kind` | {'str': 1116} |
| `memoryTuning` | {'bool': 1116} |
| `memoryWatchPssKb` | {'int': 1116} |
| `picomPssKb` | {'int': 1116} |
| `playwrightServerPssKb` | {'int': 1116} |
| `playwrightWorkerPssKb` | {'int': 1116} |
| `sandHostPssKb` | {'int': 1116} |
| `sessionSyncPssKb` | {'int': 1116} |
| `storeFusePssKb` | {'int': 1116} |
| `supervisorPssKb` | {'int': 1116} |
| `systemdJournaldPssKb` | {'int': 1116} |
| `systemdOtherPssKb` | {'int': 1116} |
| `trustAnchorsPssKb` | {'int': 1116} |
| `uaGovernorPssKb` | {'int': 1116} |
| `unrecognizedNodeProcesses` | {'int': 1116} |
| `unrecognizedNodePssKb` | {'int': 1116} |
| `unrecognizedOtherPssKb` | {'int': 1116} |
| `webBotAuthPssKb` | {'int': 1116} |
| `websockifyPssKb` | {'int': 1116} |
| `windowRouterPssKb` | {'int': 1116} |
| `x11vncPssKb` | {'int': 1116} |
| `xfcePanelPssKb` | {'int': 1116} |
| `xfwm4PssKb` | {'int': 1116} |
| `xvfbPssKb` | {'int': 1116} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 228} |
| `kind` | {'str': 228} |
| `source` | {'str': 228} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1116 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
