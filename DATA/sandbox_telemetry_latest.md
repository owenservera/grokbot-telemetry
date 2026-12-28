# sandbox_telemetry_parse — 2026-12-28 17:49:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=237631 lines=344
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 153 |
| `process_role_sample` | 153 |
| `store_fuse_start` | 30 |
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
| `chromeBrowserPssKb` | {'int': 153} |
| `chromeGpuPssKb` | {'int': 153} |
| `chromeOtherPssKb` | {'int': 153} |
| `chromeProcesses` | {'int': 153} |
| `chromeProfiles` | {'int': 153} |
| `chromeRendererMaxPssKb` | {'int': 153} |
| `chromeRendererPssKb` | {'int': 153} |
| `chromeRenderers` | {'int': 153} |
| `chromeTabs` | {'int': 153} |
| `chromeTabsProbedProfiles` | {'int': 153} |
| `chromeUtilityPssKb` | {'int': 153} |
| `desktopPssKb` | {'int': 153} |
| `hostPssKb` | {'int': 153} |
| `initMode` | {'str': 153} |
| `kind` | {'str': 153} |
| `memAvailableKb` | {'int': 153} |
| `memTotalKb` | {'int': 153} |
| `memoryTuning` | {'bool': 153} |
| `otherPssKb` | {'int': 153} |
| `processes` | {'int': 153} |
| `pssFallbackProcesses` | {'int': 153} |
| `pssShmemKb` | {'int': 153} |
| `shmemKb` | {'int': 153} |
| `systemdProcesses` | {'int': 153} |
| `systemdPssKb` | {'int': 153} |
| `tmpfsDevShmKb` | {'int': 153} |
| `tmpfsOtherKb` | {'int': 153} |
| `tmpfsRunKb` | {'int': 153} |
| `tmpfsRunUserKb` | {'int': 153} |
| `tmpfsTailnetKb` | {'int': 153} |
| `tmpfsTotalUsedKb` | {'int': 153} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 153} |
| `boundedLogPssKb` | {'int': 153} |
| `boxNodeOtherPssKb` | {'int': 153} |
| `boxSystemPssKb` | {'int': 153} |
| `cookiePersistPssKb` | {'int': 153} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 153} |
| `desktopOtherPssKb` | {'int': 153} |
| `egressTunnelPssKb` | {'int': 153} |
| `execDaemonPrimaryPssKb` | {'int': 153} |
| `execDaemonWindowProcesses` | {'int': 153} |
| `execDaemonWindowPssKb` | {'int': 153} |
| `exitWatchPssKb` | {'int': 153} |
| `kind` | {'str': 153} |
| `memoryTuning` | {'bool': 153} |
| `memoryWatchPssKb` | {'int': 153} |
| `picomPssKb` | {'int': 153} |
| `playwrightServerPssKb` | {'int': 153} |
| `playwrightWorkerPssKb` | {'int': 153} |
| `sandHostPssKb` | {'int': 153} |
| `sessionSyncPssKb` | {'int': 153} |
| `storeFusePssKb` | {'int': 153} |
| `supervisorPssKb` | {'int': 153} |
| `systemdJournaldPssKb` | {'int': 153} |
| `systemdOtherPssKb` | {'int': 153} |
| `trustAnchorsPssKb` | {'int': 153} |
| `uaGovernorPssKb` | {'int': 153} |
| `unrecognizedNodeProcesses` | {'int': 153} |
| `unrecognizedNodePssKb` | {'int': 153} |
| `unrecognizedOtherPssKb` | {'int': 153} |
| `webBotAuthPssKb` | {'int': 153} |
| `websockifyPssKb` | {'int': 153} |
| `windowRouterPssKb` | {'int': 153} |
| `x11vncPssKb` | {'int': 153} |
| `xfcePanelPssKb` | {'int': 153} |
| `xfwm4PssKb` | {'int': 153} |
| `xvfbPssKb` | {'int': 153} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 30} |
| `kind` | {'str': 30} |
| `source` | {'str': 30} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=153 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
