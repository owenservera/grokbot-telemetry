# sandbox_telemetry_parse — 2026-12-30 18:47:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3496701 lines=4968
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2257 |
| `process_role_sample` | 2257 |
| `store_fuse_start` | 446 |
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
| `chromeBrowserPssKb` | {'int': 2257} |
| `chromeGpuPssKb` | {'int': 2257} |
| `chromeOtherPssKb` | {'int': 2257} |
| `chromeProcesses` | {'int': 2257} |
| `chromeProfiles` | {'int': 2257} |
| `chromeRendererMaxPssKb` | {'int': 2257} |
| `chromeRendererPssKb` | {'int': 2257} |
| `chromeRenderers` | {'int': 2257} |
| `chromeTabs` | {'int': 2257} |
| `chromeTabsProbedProfiles` | {'int': 2257} |
| `chromeUtilityPssKb` | {'int': 2257} |
| `desktopPssKb` | {'int': 2257} |
| `hostPssKb` | {'int': 2257} |
| `initMode` | {'str': 2257} |
| `kind` | {'str': 2257} |
| `memAvailableKb` | {'int': 2257} |
| `memTotalKb` | {'int': 2257} |
| `memoryTuning` | {'bool': 2257} |
| `otherPssKb` | {'int': 2257} |
| `processes` | {'int': 2257} |
| `pssFallbackProcesses` | {'int': 2257} |
| `pssShmemKb` | {'int': 2257} |
| `shmemKb` | {'int': 2257} |
| `systemdProcesses` | {'int': 2257} |
| `systemdPssKb` | {'int': 2257} |
| `tmpfsDevShmKb` | {'int': 2257} |
| `tmpfsOtherKb` | {'int': 2257} |
| `tmpfsRunKb` | {'int': 2257} |
| `tmpfsRunUserKb` | {'int': 2257} |
| `tmpfsTailnetKb` | {'int': 2257} |
| `tmpfsTotalUsedKb` | {'int': 2257} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2257} |
| `boundedLogPssKb` | {'int': 2257} |
| `boxNodeOtherPssKb` | {'int': 2257} |
| `boxSystemPssKb` | {'int': 2257} |
| `cookiePersistPssKb` | {'int': 2257} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2257} |
| `desktopOtherPssKb` | {'int': 2257} |
| `egressTunnelPssKb` | {'int': 2257} |
| `execDaemonPrimaryPssKb` | {'int': 2257} |
| `execDaemonWindowProcesses` | {'int': 2257} |
| `execDaemonWindowPssKb` | {'int': 2257} |
| `exitWatchPssKb` | {'int': 2257} |
| `kind` | {'str': 2257} |
| `memoryTuning` | {'bool': 2257} |
| `memoryWatchPssKb` | {'int': 2257} |
| `picomPssKb` | {'int': 2257} |
| `playwrightServerPssKb` | {'int': 2257} |
| `playwrightWorkerPssKb` | {'int': 2257} |
| `sandHostPssKb` | {'int': 2257} |
| `sessionSyncPssKb` | {'int': 2257} |
| `storeFusePssKb` | {'int': 2257} |
| `supervisorPssKb` | {'int': 2257} |
| `systemdJournaldPssKb` | {'int': 2257} |
| `systemdOtherPssKb` | {'int': 2257} |
| `trustAnchorsPssKb` | {'int': 2257} |
| `uaGovernorPssKb` | {'int': 2257} |
| `unrecognizedNodeProcesses` | {'int': 2257} |
| `unrecognizedNodePssKb` | {'int': 2257} |
| `unrecognizedOtherPssKb` | {'int': 2257} |
| `webBotAuthPssKb` | {'int': 2257} |
| `websockifyPssKb` | {'int': 2257} |
| `windowRouterPssKb` | {'int': 2257} |
| `x11vncPssKb` | {'int': 2257} |
| `xfcePanelPssKb` | {'int': 2257} |
| `xfwm4PssKb` | {'int': 2257} |
| `xvfbPssKb` | {'int': 2257} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 446} |
| `kind` | {'str': 446} |
| `source` | {'str': 446} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2257 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
