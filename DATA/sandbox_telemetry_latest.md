# sandbox_telemetry_parse — 2026-12-31 05:53:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4222646 lines=6009
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2725 |
| `process_role_sample` | 2725 |
| `store_fuse_start` | 547 |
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
| `chromeBrowserPssKb` | {'int': 2725} |
| `chromeGpuPssKb` | {'int': 2725} |
| `chromeOtherPssKb` | {'int': 2725} |
| `chromeProcesses` | {'int': 2725} |
| `chromeProfiles` | {'int': 2725} |
| `chromeRendererMaxPssKb` | {'int': 2725} |
| `chromeRendererPssKb` | {'int': 2725} |
| `chromeRenderers` | {'int': 2725} |
| `chromeTabs` | {'int': 2725} |
| `chromeTabsProbedProfiles` | {'int': 2725} |
| `chromeUtilityPssKb` | {'int': 2725} |
| `desktopPssKb` | {'int': 2725} |
| `hostPssKb` | {'int': 2725} |
| `initMode` | {'str': 2725} |
| `kind` | {'str': 2725} |
| `memAvailableKb` | {'int': 2725} |
| `memTotalKb` | {'int': 2725} |
| `memoryTuning` | {'bool': 2725} |
| `otherPssKb` | {'int': 2725} |
| `processes` | {'int': 2725} |
| `pssFallbackProcesses` | {'int': 2725} |
| `pssShmemKb` | {'int': 2725} |
| `shmemKb` | {'int': 2725} |
| `systemdProcesses` | {'int': 2725} |
| `systemdPssKb` | {'int': 2725} |
| `tmpfsDevShmKb` | {'int': 2725} |
| `tmpfsOtherKb` | {'int': 2725} |
| `tmpfsRunKb` | {'int': 2725} |
| `tmpfsRunUserKb` | {'int': 2725} |
| `tmpfsTailnetKb` | {'int': 2725} |
| `tmpfsTotalUsedKb` | {'int': 2725} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2725} |
| `boundedLogPssKb` | {'int': 2725} |
| `boxNodeOtherPssKb` | {'int': 2725} |
| `boxSystemPssKb` | {'int': 2725} |
| `cookiePersistPssKb` | {'int': 2725} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2725} |
| `desktopOtherPssKb` | {'int': 2725} |
| `egressTunnelPssKb` | {'int': 2725} |
| `execDaemonPrimaryPssKb` | {'int': 2725} |
| `execDaemonWindowProcesses` | {'int': 2725} |
| `execDaemonWindowPssKb` | {'int': 2725} |
| `exitWatchPssKb` | {'int': 2725} |
| `kind` | {'str': 2725} |
| `memoryTuning` | {'bool': 2725} |
| `memoryWatchPssKb` | {'int': 2725} |
| `picomPssKb` | {'int': 2725} |
| `playwrightServerPssKb` | {'int': 2725} |
| `playwrightWorkerPssKb` | {'int': 2725} |
| `sandHostPssKb` | {'int': 2725} |
| `sessionSyncPssKb` | {'int': 2725} |
| `storeFusePssKb` | {'int': 2725} |
| `supervisorPssKb` | {'int': 2725} |
| `systemdJournaldPssKb` | {'int': 2725} |
| `systemdOtherPssKb` | {'int': 2725} |
| `trustAnchorsPssKb` | {'int': 2725} |
| `uaGovernorPssKb` | {'int': 2725} |
| `unrecognizedNodeProcesses` | {'int': 2725} |
| `unrecognizedNodePssKb` | {'int': 2725} |
| `unrecognizedOtherPssKb` | {'int': 2725} |
| `webBotAuthPssKb` | {'int': 2725} |
| `websockifyPssKb` | {'int': 2725} |
| `windowRouterPssKb` | {'int': 2725} |
| `x11vncPssKb` | {'int': 2725} |
| `xfcePanelPssKb` | {'int': 2725} |
| `xfwm4PssKb` | {'int': 2725} |
| `xvfbPssKb` | {'int': 2725} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 547} |
| `kind` | {'str': 547} |
| `source` | {'str': 547} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2725 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
