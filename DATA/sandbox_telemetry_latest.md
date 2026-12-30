# sandbox_telemetry_parse — 2026-12-30 20:09:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3588031 lines=5097
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2316 |
| `process_role_sample` | 2316 |
| `store_fuse_start` | 457 |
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
| `chromeBrowserPssKb` | {'int': 2316} |
| `chromeGpuPssKb` | {'int': 2316} |
| `chromeOtherPssKb` | {'int': 2316} |
| `chromeProcesses` | {'int': 2316} |
| `chromeProfiles` | {'int': 2316} |
| `chromeRendererMaxPssKb` | {'int': 2316} |
| `chromeRendererPssKb` | {'int': 2316} |
| `chromeRenderers` | {'int': 2316} |
| `chromeTabs` | {'int': 2316} |
| `chromeTabsProbedProfiles` | {'int': 2316} |
| `chromeUtilityPssKb` | {'int': 2316} |
| `desktopPssKb` | {'int': 2316} |
| `hostPssKb` | {'int': 2316} |
| `initMode` | {'str': 2316} |
| `kind` | {'str': 2316} |
| `memAvailableKb` | {'int': 2316} |
| `memTotalKb` | {'int': 2316} |
| `memoryTuning` | {'bool': 2316} |
| `otherPssKb` | {'int': 2316} |
| `processes` | {'int': 2316} |
| `pssFallbackProcesses` | {'int': 2316} |
| `pssShmemKb` | {'int': 2316} |
| `shmemKb` | {'int': 2316} |
| `systemdProcesses` | {'int': 2316} |
| `systemdPssKb` | {'int': 2316} |
| `tmpfsDevShmKb` | {'int': 2316} |
| `tmpfsOtherKb` | {'int': 2316} |
| `tmpfsRunKb` | {'int': 2316} |
| `tmpfsRunUserKb` | {'int': 2316} |
| `tmpfsTailnetKb` | {'int': 2316} |
| `tmpfsTotalUsedKb` | {'int': 2316} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2316} |
| `boundedLogPssKb` | {'int': 2316} |
| `boxNodeOtherPssKb` | {'int': 2316} |
| `boxSystemPssKb` | {'int': 2316} |
| `cookiePersistPssKb` | {'int': 2316} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2316} |
| `desktopOtherPssKb` | {'int': 2316} |
| `egressTunnelPssKb` | {'int': 2316} |
| `execDaemonPrimaryPssKb` | {'int': 2316} |
| `execDaemonWindowProcesses` | {'int': 2316} |
| `execDaemonWindowPssKb` | {'int': 2316} |
| `exitWatchPssKb` | {'int': 2316} |
| `kind` | {'str': 2316} |
| `memoryTuning` | {'bool': 2316} |
| `memoryWatchPssKb` | {'int': 2316} |
| `picomPssKb` | {'int': 2316} |
| `playwrightServerPssKb` | {'int': 2316} |
| `playwrightWorkerPssKb` | {'int': 2316} |
| `sandHostPssKb` | {'int': 2316} |
| `sessionSyncPssKb` | {'int': 2316} |
| `storeFusePssKb` | {'int': 2316} |
| `supervisorPssKb` | {'int': 2316} |
| `systemdJournaldPssKb` | {'int': 2316} |
| `systemdOtherPssKb` | {'int': 2316} |
| `trustAnchorsPssKb` | {'int': 2316} |
| `uaGovernorPssKb` | {'int': 2316} |
| `unrecognizedNodeProcesses` | {'int': 2316} |
| `unrecognizedNodePssKb` | {'int': 2316} |
| `unrecognizedOtherPssKb` | {'int': 2316} |
| `webBotAuthPssKb` | {'int': 2316} |
| `websockifyPssKb` | {'int': 2316} |
| `windowRouterPssKb` | {'int': 2316} |
| `x11vncPssKb` | {'int': 2316} |
| `xfcePanelPssKb` | {'int': 2316} |
| `xfwm4PssKb` | {'int': 2316} |
| `xvfbPssKb` | {'int': 2316} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 457} |
| `kind` | {'str': 457} |
| `source` | {'str': 457} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2316 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
