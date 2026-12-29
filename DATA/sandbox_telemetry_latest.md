# sandbox_telemetry_parse — 2026-12-30 00:13:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2268315 lines=3225
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1464 |
| `process_role_sample` | 1464 |
| `store_fuse_start` | 289 |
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
| `chromeBrowserPssKb` | {'int': 1464} |
| `chromeGpuPssKb` | {'int': 1464} |
| `chromeOtherPssKb` | {'int': 1464} |
| `chromeProcesses` | {'int': 1464} |
| `chromeProfiles` | {'int': 1464} |
| `chromeRendererMaxPssKb` | {'int': 1464} |
| `chromeRendererPssKb` | {'int': 1464} |
| `chromeRenderers` | {'int': 1464} |
| `chromeTabs` | {'int': 1464} |
| `chromeTabsProbedProfiles` | {'int': 1464} |
| `chromeUtilityPssKb` | {'int': 1464} |
| `desktopPssKb` | {'int': 1464} |
| `hostPssKb` | {'int': 1464} |
| `initMode` | {'str': 1464} |
| `kind` | {'str': 1464} |
| `memAvailableKb` | {'int': 1464} |
| `memTotalKb` | {'int': 1464} |
| `memoryTuning` | {'bool': 1464} |
| `otherPssKb` | {'int': 1464} |
| `processes` | {'int': 1464} |
| `pssFallbackProcesses` | {'int': 1464} |
| `pssShmemKb` | {'int': 1464} |
| `shmemKb` | {'int': 1464} |
| `systemdProcesses` | {'int': 1464} |
| `systemdPssKb` | {'int': 1464} |
| `tmpfsDevShmKb` | {'int': 1464} |
| `tmpfsOtherKb` | {'int': 1464} |
| `tmpfsRunKb` | {'int': 1464} |
| `tmpfsRunUserKb` | {'int': 1464} |
| `tmpfsTailnetKb` | {'int': 1464} |
| `tmpfsTotalUsedKb` | {'int': 1464} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1464} |
| `boundedLogPssKb` | {'int': 1464} |
| `boxNodeOtherPssKb` | {'int': 1464} |
| `boxSystemPssKb` | {'int': 1464} |
| `cookiePersistPssKb` | {'int': 1464} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1464} |
| `desktopOtherPssKb` | {'int': 1464} |
| `egressTunnelPssKb` | {'int': 1464} |
| `execDaemonPrimaryPssKb` | {'int': 1464} |
| `execDaemonWindowProcesses` | {'int': 1464} |
| `execDaemonWindowPssKb` | {'int': 1464} |
| `exitWatchPssKb` | {'int': 1464} |
| `kind` | {'str': 1464} |
| `memoryTuning` | {'bool': 1464} |
| `memoryWatchPssKb` | {'int': 1464} |
| `picomPssKb` | {'int': 1464} |
| `playwrightServerPssKb` | {'int': 1464} |
| `playwrightWorkerPssKb` | {'int': 1464} |
| `sandHostPssKb` | {'int': 1464} |
| `sessionSyncPssKb` | {'int': 1464} |
| `storeFusePssKb` | {'int': 1464} |
| `supervisorPssKb` | {'int': 1464} |
| `systemdJournaldPssKb` | {'int': 1464} |
| `systemdOtherPssKb` | {'int': 1464} |
| `trustAnchorsPssKb` | {'int': 1464} |
| `uaGovernorPssKb` | {'int': 1464} |
| `unrecognizedNodeProcesses` | {'int': 1464} |
| `unrecognizedNodePssKb` | {'int': 1464} |
| `unrecognizedOtherPssKb` | {'int': 1464} |
| `webBotAuthPssKb` | {'int': 1464} |
| `websockifyPssKb` | {'int': 1464} |
| `windowRouterPssKb` | {'int': 1464} |
| `x11vncPssKb` | {'int': 1464} |
| `xfcePanelPssKb` | {'int': 1464} |
| `xfwm4PssKb` | {'int': 1464} |
| `xvfbPssKb` | {'int': 1464} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 289} |
| `kind` | {'str': 289} |
| `source` | {'str': 289} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1464 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
