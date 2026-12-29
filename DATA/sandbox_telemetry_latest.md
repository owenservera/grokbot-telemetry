# sandbox_telemetry_parse — 2026-12-30 00:19:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2274525 lines=3234
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1468 |
| `process_role_sample` | 1468 |
| `store_fuse_start` | 290 |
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
| `chromeBrowserPssKb` | {'int': 1468} |
| `chromeGpuPssKb` | {'int': 1468} |
| `chromeOtherPssKb` | {'int': 1468} |
| `chromeProcesses` | {'int': 1468} |
| `chromeProfiles` | {'int': 1468} |
| `chromeRendererMaxPssKb` | {'int': 1468} |
| `chromeRendererPssKb` | {'int': 1468} |
| `chromeRenderers` | {'int': 1468} |
| `chromeTabs` | {'int': 1468} |
| `chromeTabsProbedProfiles` | {'int': 1468} |
| `chromeUtilityPssKb` | {'int': 1468} |
| `desktopPssKb` | {'int': 1468} |
| `hostPssKb` | {'int': 1468} |
| `initMode` | {'str': 1468} |
| `kind` | {'str': 1468} |
| `memAvailableKb` | {'int': 1468} |
| `memTotalKb` | {'int': 1468} |
| `memoryTuning` | {'bool': 1468} |
| `otherPssKb` | {'int': 1468} |
| `processes` | {'int': 1468} |
| `pssFallbackProcesses` | {'int': 1468} |
| `pssShmemKb` | {'int': 1468} |
| `shmemKb` | {'int': 1468} |
| `systemdProcesses` | {'int': 1468} |
| `systemdPssKb` | {'int': 1468} |
| `tmpfsDevShmKb` | {'int': 1468} |
| `tmpfsOtherKb` | {'int': 1468} |
| `tmpfsRunKb` | {'int': 1468} |
| `tmpfsRunUserKb` | {'int': 1468} |
| `tmpfsTailnetKb` | {'int': 1468} |
| `tmpfsTotalUsedKb` | {'int': 1468} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1468} |
| `boundedLogPssKb` | {'int': 1468} |
| `boxNodeOtherPssKb` | {'int': 1468} |
| `boxSystemPssKb` | {'int': 1468} |
| `cookiePersistPssKb` | {'int': 1468} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1468} |
| `desktopOtherPssKb` | {'int': 1468} |
| `egressTunnelPssKb` | {'int': 1468} |
| `execDaemonPrimaryPssKb` | {'int': 1468} |
| `execDaemonWindowProcesses` | {'int': 1468} |
| `execDaemonWindowPssKb` | {'int': 1468} |
| `exitWatchPssKb` | {'int': 1468} |
| `kind` | {'str': 1468} |
| `memoryTuning` | {'bool': 1468} |
| `memoryWatchPssKb` | {'int': 1468} |
| `picomPssKb` | {'int': 1468} |
| `playwrightServerPssKb` | {'int': 1468} |
| `playwrightWorkerPssKb` | {'int': 1468} |
| `sandHostPssKb` | {'int': 1468} |
| `sessionSyncPssKb` | {'int': 1468} |
| `storeFusePssKb` | {'int': 1468} |
| `supervisorPssKb` | {'int': 1468} |
| `systemdJournaldPssKb` | {'int': 1468} |
| `systemdOtherPssKb` | {'int': 1468} |
| `trustAnchorsPssKb` | {'int': 1468} |
| `uaGovernorPssKb` | {'int': 1468} |
| `unrecognizedNodeProcesses` | {'int': 1468} |
| `unrecognizedNodePssKb` | {'int': 1468} |
| `unrecognizedOtherPssKb` | {'int': 1468} |
| `webBotAuthPssKb` | {'int': 1468} |
| `websockifyPssKb` | {'int': 1468} |
| `windowRouterPssKb` | {'int': 1468} |
| `x11vncPssKb` | {'int': 1468} |
| `xfcePanelPssKb` | {'int': 1468} |
| `xfwm4PssKb` | {'int': 1468} |
| `xvfbPssKb` | {'int': 1468} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 290} |
| `kind` | {'str': 290} |
| `source` | {'str': 290} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1468 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
