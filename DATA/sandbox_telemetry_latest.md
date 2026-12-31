# sandbox_telemetry_parse — 2026-12-31 12:26:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4653379 lines=6621
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3003 |
| `process_role_sample` | 3003 |
| `store_fuse_start` | 603 |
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
| `chromeBrowserPssKb` | {'int': 3003} |
| `chromeGpuPssKb` | {'int': 3003} |
| `chromeOtherPssKb` | {'int': 3003} |
| `chromeProcesses` | {'int': 3003} |
| `chromeProfiles` | {'int': 3003} |
| `chromeRendererMaxPssKb` | {'int': 3003} |
| `chromeRendererPssKb` | {'int': 3003} |
| `chromeRenderers` | {'int': 3003} |
| `chromeTabs` | {'int': 3003} |
| `chromeTabsProbedProfiles` | {'int': 3003} |
| `chromeUtilityPssKb` | {'int': 3003} |
| `desktopPssKb` | {'int': 3003} |
| `hostPssKb` | {'int': 3003} |
| `initMode` | {'str': 3003} |
| `kind` | {'str': 3003} |
| `memAvailableKb` | {'int': 3003} |
| `memTotalKb` | {'int': 3003} |
| `memoryTuning` | {'bool': 3003} |
| `otherPssKb` | {'int': 3003} |
| `processes` | {'int': 3003} |
| `pssFallbackProcesses` | {'int': 3003} |
| `pssShmemKb` | {'int': 3003} |
| `shmemKb` | {'int': 3003} |
| `systemdProcesses` | {'int': 3003} |
| `systemdPssKb` | {'int': 3003} |
| `tmpfsDevShmKb` | {'int': 3003} |
| `tmpfsOtherKb` | {'int': 3003} |
| `tmpfsRunKb` | {'int': 3003} |
| `tmpfsRunUserKb` | {'int': 3003} |
| `tmpfsTailnetKb` | {'int': 3003} |
| `tmpfsTotalUsedKb` | {'int': 3003} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3003} |
| `boundedLogPssKb` | {'int': 3003} |
| `boxNodeOtherPssKb` | {'int': 3003} |
| `boxSystemPssKb` | {'int': 3003} |
| `cookiePersistPssKb` | {'int': 3003} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3003} |
| `desktopOtherPssKb` | {'int': 3003} |
| `egressTunnelPssKb` | {'int': 3003} |
| `execDaemonPrimaryPssKb` | {'int': 3003} |
| `execDaemonWindowProcesses` | {'int': 3003} |
| `execDaemonWindowPssKb` | {'int': 3003} |
| `exitWatchPssKb` | {'int': 3003} |
| `kind` | {'str': 3003} |
| `memoryTuning` | {'bool': 3003} |
| `memoryWatchPssKb` | {'int': 3003} |
| `picomPssKb` | {'int': 3003} |
| `playwrightServerPssKb` | {'int': 3003} |
| `playwrightWorkerPssKb` | {'int': 3003} |
| `sandHostPssKb` | {'int': 3003} |
| `sessionSyncPssKb` | {'int': 3003} |
| `storeFusePssKb` | {'int': 3003} |
| `supervisorPssKb` | {'int': 3003} |
| `systemdJournaldPssKb` | {'int': 3003} |
| `systemdOtherPssKb` | {'int': 3003} |
| `trustAnchorsPssKb` | {'int': 3003} |
| `uaGovernorPssKb` | {'int': 3003} |
| `unrecognizedNodeProcesses` | {'int': 3003} |
| `unrecognizedNodePssKb` | {'int': 3003} |
| `unrecognizedOtherPssKb` | {'int': 3003} |
| `webBotAuthPssKb` | {'int': 3003} |
| `websockifyPssKb` | {'int': 3003} |
| `windowRouterPssKb` | {'int': 3003} |
| `x11vncPssKb` | {'int': 3003} |
| `xfcePanelPssKb` | {'int': 3003} |
| `xfwm4PssKb` | {'int': 3003} |
| `xvfbPssKb` | {'int': 3003} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 603} |
| `kind` | {'str': 603} |
| `source` | {'str': 603} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3003 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
