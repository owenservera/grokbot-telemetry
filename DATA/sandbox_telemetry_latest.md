# sandbox_telemetry_parse — 2026-12-28 20:26:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=412901 lines=596
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 266 |
| `process_role_sample` | 266 |
| `store_fuse_start` | 56 |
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
| `chromeBrowserPssKb` | {'int': 266} |
| `chromeGpuPssKb` | {'int': 266} |
| `chromeOtherPssKb` | {'int': 266} |
| `chromeProcesses` | {'int': 266} |
| `chromeProfiles` | {'int': 266} |
| `chromeRendererMaxPssKb` | {'int': 266} |
| `chromeRendererPssKb` | {'int': 266} |
| `chromeRenderers` | {'int': 266} |
| `chromeTabs` | {'int': 266} |
| `chromeTabsProbedProfiles` | {'int': 266} |
| `chromeUtilityPssKb` | {'int': 266} |
| `desktopPssKb` | {'int': 266} |
| `hostPssKb` | {'int': 266} |
| `initMode` | {'str': 266} |
| `kind` | {'str': 266} |
| `memAvailableKb` | {'int': 266} |
| `memTotalKb` | {'int': 266} |
| `memoryTuning` | {'bool': 266} |
| `otherPssKb` | {'int': 266} |
| `processes` | {'int': 266} |
| `pssFallbackProcesses` | {'int': 266} |
| `pssShmemKb` | {'int': 266} |
| `shmemKb` | {'int': 266} |
| `systemdProcesses` | {'int': 266} |
| `systemdPssKb` | {'int': 266} |
| `tmpfsDevShmKb` | {'int': 266} |
| `tmpfsOtherKb` | {'int': 266} |
| `tmpfsRunKb` | {'int': 266} |
| `tmpfsRunUserKb` | {'int': 266} |
| `tmpfsTailnetKb` | {'int': 266} |
| `tmpfsTotalUsedKb` | {'int': 266} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 266} |
| `boundedLogPssKb` | {'int': 266} |
| `boxNodeOtherPssKb` | {'int': 266} |
| `boxSystemPssKb` | {'int': 266} |
| `cookiePersistPssKb` | {'int': 266} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 266} |
| `desktopOtherPssKb` | {'int': 266} |
| `egressTunnelPssKb` | {'int': 266} |
| `execDaemonPrimaryPssKb` | {'int': 266} |
| `execDaemonWindowProcesses` | {'int': 266} |
| `execDaemonWindowPssKb` | {'int': 266} |
| `exitWatchPssKb` | {'int': 266} |
| `kind` | {'str': 266} |
| `memoryTuning` | {'bool': 266} |
| `memoryWatchPssKb` | {'int': 266} |
| `picomPssKb` | {'int': 266} |
| `playwrightServerPssKb` | {'int': 266} |
| `playwrightWorkerPssKb` | {'int': 266} |
| `sandHostPssKb` | {'int': 266} |
| `sessionSyncPssKb` | {'int': 266} |
| `storeFusePssKb` | {'int': 266} |
| `supervisorPssKb` | {'int': 266} |
| `systemdJournaldPssKb` | {'int': 266} |
| `systemdOtherPssKb` | {'int': 266} |
| `trustAnchorsPssKb` | {'int': 266} |
| `uaGovernorPssKb` | {'int': 266} |
| `unrecognizedNodeProcesses` | {'int': 266} |
| `unrecognizedNodePssKb` | {'int': 266} |
| `unrecognizedOtherPssKb` | {'int': 266} |
| `webBotAuthPssKb` | {'int': 266} |
| `websockifyPssKb` | {'int': 266} |
| `windowRouterPssKb` | {'int': 266} |
| `x11vncPssKb` | {'int': 266} |
| `xfcePanelPssKb` | {'int': 266} |
| `xfwm4PssKb` | {'int': 266} |
| `xvfbPssKb` | {'int': 266} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 56} |
| `kind` | {'str': 56} |
| `source` | {'str': 56} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=266 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
