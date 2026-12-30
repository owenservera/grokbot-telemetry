# sandbox_telemetry_parse — 2026-12-30 14:53:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3253125 lines=4617
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2100 |
| `process_role_sample` | 2100 |
| `store_fuse_start` | 409 |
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
| `chromeBrowserPssKb` | {'int': 2100} |
| `chromeGpuPssKb` | {'int': 2100} |
| `chromeOtherPssKb` | {'int': 2100} |
| `chromeProcesses` | {'int': 2100} |
| `chromeProfiles` | {'int': 2100} |
| `chromeRendererMaxPssKb` | {'int': 2100} |
| `chromeRendererPssKb` | {'int': 2100} |
| `chromeRenderers` | {'int': 2100} |
| `chromeTabs` | {'int': 2100} |
| `chromeTabsProbedProfiles` | {'int': 2100} |
| `chromeUtilityPssKb` | {'int': 2100} |
| `desktopPssKb` | {'int': 2100} |
| `hostPssKb` | {'int': 2100} |
| `initMode` | {'str': 2100} |
| `kind` | {'str': 2100} |
| `memAvailableKb` | {'int': 2100} |
| `memTotalKb` | {'int': 2100} |
| `memoryTuning` | {'bool': 2100} |
| `otherPssKb` | {'int': 2100} |
| `processes` | {'int': 2100} |
| `pssFallbackProcesses` | {'int': 2100} |
| `pssShmemKb` | {'int': 2100} |
| `shmemKb` | {'int': 2100} |
| `systemdProcesses` | {'int': 2100} |
| `systemdPssKb` | {'int': 2100} |
| `tmpfsDevShmKb` | {'int': 2100} |
| `tmpfsOtherKb` | {'int': 2100} |
| `tmpfsRunKb` | {'int': 2100} |
| `tmpfsRunUserKb` | {'int': 2100} |
| `tmpfsTailnetKb` | {'int': 2100} |
| `tmpfsTotalUsedKb` | {'int': 2100} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2100} |
| `boundedLogPssKb` | {'int': 2100} |
| `boxNodeOtherPssKb` | {'int': 2100} |
| `boxSystemPssKb` | {'int': 2100} |
| `cookiePersistPssKb` | {'int': 2100} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2100} |
| `desktopOtherPssKb` | {'int': 2100} |
| `egressTunnelPssKb` | {'int': 2100} |
| `execDaemonPrimaryPssKb` | {'int': 2100} |
| `execDaemonWindowProcesses` | {'int': 2100} |
| `execDaemonWindowPssKb` | {'int': 2100} |
| `exitWatchPssKb` | {'int': 2100} |
| `kind` | {'str': 2100} |
| `memoryTuning` | {'bool': 2100} |
| `memoryWatchPssKb` | {'int': 2100} |
| `picomPssKb` | {'int': 2100} |
| `playwrightServerPssKb` | {'int': 2100} |
| `playwrightWorkerPssKb` | {'int': 2100} |
| `sandHostPssKb` | {'int': 2100} |
| `sessionSyncPssKb` | {'int': 2100} |
| `storeFusePssKb` | {'int': 2100} |
| `supervisorPssKb` | {'int': 2100} |
| `systemdJournaldPssKb` | {'int': 2100} |
| `systemdOtherPssKb` | {'int': 2100} |
| `trustAnchorsPssKb` | {'int': 2100} |
| `uaGovernorPssKb` | {'int': 2100} |
| `unrecognizedNodeProcesses` | {'int': 2100} |
| `unrecognizedNodePssKb` | {'int': 2100} |
| `unrecognizedOtherPssKb` | {'int': 2100} |
| `webBotAuthPssKb` | {'int': 2100} |
| `websockifyPssKb` | {'int': 2100} |
| `windowRouterPssKb` | {'int': 2100} |
| `x11vncPssKb` | {'int': 2100} |
| `xfcePanelPssKb` | {'int': 2100} |
| `xfwm4PssKb` | {'int': 2100} |
| `xvfbPssKb` | {'int': 2100} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 409} |
| `kind` | {'str': 409} |
| `source` | {'str': 409} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2100 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
