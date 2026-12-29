# sandbox_telemetry_parse — 2026-12-29 11:12:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1412037 lines=2012
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 911 |
| `process_role_sample` | 911 |
| `store_fuse_start` | 182 |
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
| `chromeBrowserPssKb` | {'int': 911} |
| `chromeGpuPssKb` | {'int': 911} |
| `chromeOtherPssKb` | {'int': 911} |
| `chromeProcesses` | {'int': 911} |
| `chromeProfiles` | {'int': 911} |
| `chromeRendererMaxPssKb` | {'int': 911} |
| `chromeRendererPssKb` | {'int': 911} |
| `chromeRenderers` | {'int': 911} |
| `chromeTabs` | {'int': 911} |
| `chromeTabsProbedProfiles` | {'int': 911} |
| `chromeUtilityPssKb` | {'int': 911} |
| `desktopPssKb` | {'int': 911} |
| `hostPssKb` | {'int': 911} |
| `initMode` | {'str': 911} |
| `kind` | {'str': 911} |
| `memAvailableKb` | {'int': 911} |
| `memTotalKb` | {'int': 911} |
| `memoryTuning` | {'bool': 911} |
| `otherPssKb` | {'int': 911} |
| `processes` | {'int': 911} |
| `pssFallbackProcesses` | {'int': 911} |
| `pssShmemKb` | {'int': 911} |
| `shmemKb` | {'int': 911} |
| `systemdProcesses` | {'int': 911} |
| `systemdPssKb` | {'int': 911} |
| `tmpfsDevShmKb` | {'int': 911} |
| `tmpfsOtherKb` | {'int': 911} |
| `tmpfsRunKb` | {'int': 911} |
| `tmpfsRunUserKb` | {'int': 911} |
| `tmpfsTailnetKb` | {'int': 911} |
| `tmpfsTotalUsedKb` | {'int': 911} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 911} |
| `boundedLogPssKb` | {'int': 911} |
| `boxNodeOtherPssKb` | {'int': 911} |
| `boxSystemPssKb` | {'int': 911} |
| `cookiePersistPssKb` | {'int': 911} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 911} |
| `desktopOtherPssKb` | {'int': 911} |
| `egressTunnelPssKb` | {'int': 911} |
| `execDaemonPrimaryPssKb` | {'int': 911} |
| `execDaemonWindowProcesses` | {'int': 911} |
| `execDaemonWindowPssKb` | {'int': 911} |
| `exitWatchPssKb` | {'int': 911} |
| `kind` | {'str': 911} |
| `memoryTuning` | {'bool': 911} |
| `memoryWatchPssKb` | {'int': 911} |
| `picomPssKb` | {'int': 911} |
| `playwrightServerPssKb` | {'int': 911} |
| `playwrightWorkerPssKb` | {'int': 911} |
| `sandHostPssKb` | {'int': 911} |
| `sessionSyncPssKb` | {'int': 911} |
| `storeFusePssKb` | {'int': 911} |
| `supervisorPssKb` | {'int': 911} |
| `systemdJournaldPssKb` | {'int': 911} |
| `systemdOtherPssKb` | {'int': 911} |
| `trustAnchorsPssKb` | {'int': 911} |
| `uaGovernorPssKb` | {'int': 911} |
| `unrecognizedNodeProcesses` | {'int': 911} |
| `unrecognizedNodePssKb` | {'int': 911} |
| `unrecognizedOtherPssKb` | {'int': 911} |
| `webBotAuthPssKb` | {'int': 911} |
| `websockifyPssKb` | {'int': 911} |
| `windowRouterPssKb` | {'int': 911} |
| `x11vncPssKb` | {'int': 911} |
| `xfcePanelPssKb` | {'int': 911} |
| `xfwm4PssKb` | {'int': 911} |
| `xvfbPssKb` | {'int': 911} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 182} |
| `kind` | {'str': 182} |
| `source` | {'str': 182} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=911 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
