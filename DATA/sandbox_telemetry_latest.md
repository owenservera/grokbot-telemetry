# sandbox_telemetry_parse — 2026-12-31 14:47:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4804081 lines=6840
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3100 |
| `process_role_sample` | 3100 |
| `store_fuse_start` | 628 |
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
| `chromeBrowserPssKb` | {'int': 3100} |
| `chromeGpuPssKb` | {'int': 3100} |
| `chromeOtherPssKb` | {'int': 3100} |
| `chromeProcesses` | {'int': 3100} |
| `chromeProfiles` | {'int': 3100} |
| `chromeRendererMaxPssKb` | {'int': 3100} |
| `chromeRendererPssKb` | {'int': 3100} |
| `chromeRenderers` | {'int': 3100} |
| `chromeTabs` | {'int': 3100} |
| `chromeTabsProbedProfiles` | {'int': 3100} |
| `chromeUtilityPssKb` | {'int': 3100} |
| `desktopPssKb` | {'int': 3100} |
| `hostPssKb` | {'int': 3100} |
| `initMode` | {'str': 3100} |
| `kind` | {'str': 3100} |
| `memAvailableKb` | {'int': 3100} |
| `memTotalKb` | {'int': 3100} |
| `memoryTuning` | {'bool': 3100} |
| `otherPssKb` | {'int': 3100} |
| `processes` | {'int': 3100} |
| `pssFallbackProcesses` | {'int': 3100} |
| `pssShmemKb` | {'int': 3100} |
| `shmemKb` | {'int': 3100} |
| `systemdProcesses` | {'int': 3100} |
| `systemdPssKb` | {'int': 3100} |
| `tmpfsDevShmKb` | {'int': 3100} |
| `tmpfsOtherKb` | {'int': 3100} |
| `tmpfsRunKb` | {'int': 3100} |
| `tmpfsRunUserKb` | {'int': 3100} |
| `tmpfsTailnetKb` | {'int': 3100} |
| `tmpfsTotalUsedKb` | {'int': 3100} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3100} |
| `boundedLogPssKb` | {'int': 3100} |
| `boxNodeOtherPssKb` | {'int': 3100} |
| `boxSystemPssKb` | {'int': 3100} |
| `cookiePersistPssKb` | {'int': 3100} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3100} |
| `desktopOtherPssKb` | {'int': 3100} |
| `egressTunnelPssKb` | {'int': 3100} |
| `execDaemonPrimaryPssKb` | {'int': 3100} |
| `execDaemonWindowProcesses` | {'int': 3100} |
| `execDaemonWindowPssKb` | {'int': 3100} |
| `exitWatchPssKb` | {'int': 3100} |
| `kind` | {'str': 3100} |
| `memoryTuning` | {'bool': 3100} |
| `memoryWatchPssKb` | {'int': 3100} |
| `picomPssKb` | {'int': 3100} |
| `playwrightServerPssKb` | {'int': 3100} |
| `playwrightWorkerPssKb` | {'int': 3100} |
| `sandHostPssKb` | {'int': 3100} |
| `sessionSyncPssKb` | {'int': 3100} |
| `storeFusePssKb` | {'int': 3100} |
| `supervisorPssKb` | {'int': 3100} |
| `systemdJournaldPssKb` | {'int': 3100} |
| `systemdOtherPssKb` | {'int': 3100} |
| `trustAnchorsPssKb` | {'int': 3100} |
| `uaGovernorPssKb` | {'int': 3100} |
| `unrecognizedNodeProcesses` | {'int': 3100} |
| `unrecognizedNodePssKb` | {'int': 3100} |
| `unrecognizedOtherPssKb` | {'int': 3100} |
| `webBotAuthPssKb` | {'int': 3100} |
| `websockifyPssKb` | {'int': 3100} |
| `windowRouterPssKb` | {'int': 3100} |
| `x11vncPssKb` | {'int': 3100} |
| `xfcePanelPssKb` | {'int': 3100} |
| `xfwm4PssKb` | {'int': 3100} |
| `xvfbPssKb` | {'int': 3100} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 628} |
| `kind` | {'str': 628} |
| `source` | {'str': 628} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3100 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
