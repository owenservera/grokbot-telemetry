# sandbox_telemetry_parse — 2026-12-28 19:19:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=334025 lines=486
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 215 |
| `process_role_sample` | 215 |
| `store_fuse_start` | 48 |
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
| `chromeBrowserPssKb` | {'int': 215} |
| `chromeGpuPssKb` | {'int': 215} |
| `chromeOtherPssKb` | {'int': 215} |
| `chromeProcesses` | {'int': 215} |
| `chromeProfiles` | {'int': 215} |
| `chromeRendererMaxPssKb` | {'int': 215} |
| `chromeRendererPssKb` | {'int': 215} |
| `chromeRenderers` | {'int': 215} |
| `chromeTabs` | {'int': 215} |
| `chromeTabsProbedProfiles` | {'int': 215} |
| `chromeUtilityPssKb` | {'int': 215} |
| `desktopPssKb` | {'int': 215} |
| `hostPssKb` | {'int': 215} |
| `initMode` | {'str': 215} |
| `kind` | {'str': 215} |
| `memAvailableKb` | {'int': 215} |
| `memTotalKb` | {'int': 215} |
| `memoryTuning` | {'bool': 215} |
| `otherPssKb` | {'int': 215} |
| `processes` | {'int': 215} |
| `pssFallbackProcesses` | {'int': 215} |
| `pssShmemKb` | {'int': 215} |
| `shmemKb` | {'int': 215} |
| `systemdProcesses` | {'int': 215} |
| `systemdPssKb` | {'int': 215} |
| `tmpfsDevShmKb` | {'int': 215} |
| `tmpfsOtherKb` | {'int': 215} |
| `tmpfsRunKb` | {'int': 215} |
| `tmpfsRunUserKb` | {'int': 215} |
| `tmpfsTailnetKb` | {'int': 215} |
| `tmpfsTotalUsedKb` | {'int': 215} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 215} |
| `boundedLogPssKb` | {'int': 215} |
| `boxNodeOtherPssKb` | {'int': 215} |
| `boxSystemPssKb` | {'int': 215} |
| `cookiePersistPssKb` | {'int': 215} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 215} |
| `desktopOtherPssKb` | {'int': 215} |
| `egressTunnelPssKb` | {'int': 215} |
| `execDaemonPrimaryPssKb` | {'int': 215} |
| `execDaemonWindowProcesses` | {'int': 215} |
| `execDaemonWindowPssKb` | {'int': 215} |
| `exitWatchPssKb` | {'int': 215} |
| `kind` | {'str': 215} |
| `memoryTuning` | {'bool': 215} |
| `memoryWatchPssKb` | {'int': 215} |
| `picomPssKb` | {'int': 215} |
| `playwrightServerPssKb` | {'int': 215} |
| `playwrightWorkerPssKb` | {'int': 215} |
| `sandHostPssKb` | {'int': 215} |
| `sessionSyncPssKb` | {'int': 215} |
| `storeFusePssKb` | {'int': 215} |
| `supervisorPssKb` | {'int': 215} |
| `systemdJournaldPssKb` | {'int': 215} |
| `systemdOtherPssKb` | {'int': 215} |
| `trustAnchorsPssKb` | {'int': 215} |
| `uaGovernorPssKb` | {'int': 215} |
| `unrecognizedNodeProcesses` | {'int': 215} |
| `unrecognizedNodePssKb` | {'int': 215} |
| `unrecognizedOtherPssKb` | {'int': 215} |
| `webBotAuthPssKb` | {'int': 215} |
| `websockifyPssKb` | {'int': 215} |
| `windowRouterPssKb` | {'int': 215} |
| `x11vncPssKb` | {'int': 215} |
| `xfcePanelPssKb` | {'int': 215} |
| `xfwm4PssKb` | {'int': 215} |
| `xvfbPssKb` | {'int': 215} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 48} |
| `kind` | {'str': 48} |
| `source` | {'str': 48} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=215 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
