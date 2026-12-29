# sandbox_telemetry_parse — 2026-12-29 16:11:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1722083 lines=2458
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1111 |
| `process_role_sample` | 1111 |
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
| `chromeBrowserPssKb` | {'int': 1111} |
| `chromeGpuPssKb` | {'int': 1111} |
| `chromeOtherPssKb` | {'int': 1111} |
| `chromeProcesses` | {'int': 1111} |
| `chromeProfiles` | {'int': 1111} |
| `chromeRendererMaxPssKb` | {'int': 1111} |
| `chromeRendererPssKb` | {'int': 1111} |
| `chromeRenderers` | {'int': 1111} |
| `chromeTabs` | {'int': 1111} |
| `chromeTabsProbedProfiles` | {'int': 1111} |
| `chromeUtilityPssKb` | {'int': 1111} |
| `desktopPssKb` | {'int': 1111} |
| `hostPssKb` | {'int': 1111} |
| `initMode` | {'str': 1111} |
| `kind` | {'str': 1111} |
| `memAvailableKb` | {'int': 1111} |
| `memTotalKb` | {'int': 1111} |
| `memoryTuning` | {'bool': 1111} |
| `otherPssKb` | {'int': 1111} |
| `processes` | {'int': 1111} |
| `pssFallbackProcesses` | {'int': 1111} |
| `pssShmemKb` | {'int': 1111} |
| `shmemKb` | {'int': 1111} |
| `systemdProcesses` | {'int': 1111} |
| `systemdPssKb` | {'int': 1111} |
| `tmpfsDevShmKb` | {'int': 1111} |
| `tmpfsOtherKb` | {'int': 1111} |
| `tmpfsRunKb` | {'int': 1111} |
| `tmpfsRunUserKb` | {'int': 1111} |
| `tmpfsTailnetKb` | {'int': 1111} |
| `tmpfsTotalUsedKb` | {'int': 1111} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1111} |
| `boundedLogPssKb` | {'int': 1111} |
| `boxNodeOtherPssKb` | {'int': 1111} |
| `boxSystemPssKb` | {'int': 1111} |
| `cookiePersistPssKb` | {'int': 1111} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1111} |
| `desktopOtherPssKb` | {'int': 1111} |
| `egressTunnelPssKb` | {'int': 1111} |
| `execDaemonPrimaryPssKb` | {'int': 1111} |
| `execDaemonWindowProcesses` | {'int': 1111} |
| `execDaemonWindowPssKb` | {'int': 1111} |
| `exitWatchPssKb` | {'int': 1111} |
| `kind` | {'str': 1111} |
| `memoryTuning` | {'bool': 1111} |
| `memoryWatchPssKb` | {'int': 1111} |
| `picomPssKb` | {'int': 1111} |
| `playwrightServerPssKb` | {'int': 1111} |
| `playwrightWorkerPssKb` | {'int': 1111} |
| `sandHostPssKb` | {'int': 1111} |
| `sessionSyncPssKb` | {'int': 1111} |
| `storeFusePssKb` | {'int': 1111} |
| `supervisorPssKb` | {'int': 1111} |
| `systemdJournaldPssKb` | {'int': 1111} |
| `systemdOtherPssKb` | {'int': 1111} |
| `trustAnchorsPssKb` | {'int': 1111} |
| `uaGovernorPssKb` | {'int': 1111} |
| `unrecognizedNodeProcesses` | {'int': 1111} |
| `unrecognizedNodePssKb` | {'int': 1111} |
| `unrecognizedOtherPssKb` | {'int': 1111} |
| `webBotAuthPssKb` | {'int': 1111} |
| `websockifyPssKb` | {'int': 1111} |
| `windowRouterPssKb` | {'int': 1111} |
| `x11vncPssKb` | {'int': 1111} |
| `xfcePanelPssKb` | {'int': 1111} |
| `xfwm4PssKb` | {'int': 1111} |
| `xvfbPssKb` | {'int': 1111} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 228} |
| `kind` | {'str': 228} |
| `source` | {'str': 228} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1111 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
