# sandbox_telemetry_parse — 2026-12-31 14:01:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4749718 lines=6761
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3065 |
| `process_role_sample` | 3065 |
| `store_fuse_start` | 619 |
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
| `chromeBrowserPssKb` | {'int': 3065} |
| `chromeGpuPssKb` | {'int': 3065} |
| `chromeOtherPssKb` | {'int': 3065} |
| `chromeProcesses` | {'int': 3065} |
| `chromeProfiles` | {'int': 3065} |
| `chromeRendererMaxPssKb` | {'int': 3065} |
| `chromeRendererPssKb` | {'int': 3065} |
| `chromeRenderers` | {'int': 3065} |
| `chromeTabs` | {'int': 3065} |
| `chromeTabsProbedProfiles` | {'int': 3065} |
| `chromeUtilityPssKb` | {'int': 3065} |
| `desktopPssKb` | {'int': 3065} |
| `hostPssKb` | {'int': 3065} |
| `initMode` | {'str': 3065} |
| `kind` | {'str': 3065} |
| `memAvailableKb` | {'int': 3065} |
| `memTotalKb` | {'int': 3065} |
| `memoryTuning` | {'bool': 3065} |
| `otherPssKb` | {'int': 3065} |
| `processes` | {'int': 3065} |
| `pssFallbackProcesses` | {'int': 3065} |
| `pssShmemKb` | {'int': 3065} |
| `shmemKb` | {'int': 3065} |
| `systemdProcesses` | {'int': 3065} |
| `systemdPssKb` | {'int': 3065} |
| `tmpfsDevShmKb` | {'int': 3065} |
| `tmpfsOtherKb` | {'int': 3065} |
| `tmpfsRunKb` | {'int': 3065} |
| `tmpfsRunUserKb` | {'int': 3065} |
| `tmpfsTailnetKb` | {'int': 3065} |
| `tmpfsTotalUsedKb` | {'int': 3065} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3065} |
| `boundedLogPssKb` | {'int': 3065} |
| `boxNodeOtherPssKb` | {'int': 3065} |
| `boxSystemPssKb` | {'int': 3065} |
| `cookiePersistPssKb` | {'int': 3065} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3065} |
| `desktopOtherPssKb` | {'int': 3065} |
| `egressTunnelPssKb` | {'int': 3065} |
| `execDaemonPrimaryPssKb` | {'int': 3065} |
| `execDaemonWindowProcesses` | {'int': 3065} |
| `execDaemonWindowPssKb` | {'int': 3065} |
| `exitWatchPssKb` | {'int': 3065} |
| `kind` | {'str': 3065} |
| `memoryTuning` | {'bool': 3065} |
| `memoryWatchPssKb` | {'int': 3065} |
| `picomPssKb` | {'int': 3065} |
| `playwrightServerPssKb` | {'int': 3065} |
| `playwrightWorkerPssKb` | {'int': 3065} |
| `sandHostPssKb` | {'int': 3065} |
| `sessionSyncPssKb` | {'int': 3065} |
| `storeFusePssKb` | {'int': 3065} |
| `supervisorPssKb` | {'int': 3065} |
| `systemdJournaldPssKb` | {'int': 3065} |
| `systemdOtherPssKb` | {'int': 3065} |
| `trustAnchorsPssKb` | {'int': 3065} |
| `uaGovernorPssKb` | {'int': 3065} |
| `unrecognizedNodeProcesses` | {'int': 3065} |
| `unrecognizedNodePssKb` | {'int': 3065} |
| `unrecognizedOtherPssKb` | {'int': 3065} |
| `webBotAuthPssKb` | {'int': 3065} |
| `websockifyPssKb` | {'int': 3065} |
| `windowRouterPssKb` | {'int': 3065} |
| `x11vncPssKb` | {'int': 3065} |
| `xfcePanelPssKb` | {'int': 3065} |
| `xfwm4PssKb` | {'int': 3065} |
| `xvfbPssKb` | {'int': 3065} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 619} |
| `kind` | {'str': 619} |
| `source` | {'str': 619} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3065 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
