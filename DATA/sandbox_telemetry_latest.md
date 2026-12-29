# sandbox_telemetry_parse — 2026-12-29 22:45:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2173747 lines=3090
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1403 |
| `process_role_sample` | 1403 |
| `store_fuse_start` | 276 |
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
| `chromeBrowserPssKb` | {'int': 1403} |
| `chromeGpuPssKb` | {'int': 1403} |
| `chromeOtherPssKb` | {'int': 1403} |
| `chromeProcesses` | {'int': 1403} |
| `chromeProfiles` | {'int': 1403} |
| `chromeRendererMaxPssKb` | {'int': 1403} |
| `chromeRendererPssKb` | {'int': 1403} |
| `chromeRenderers` | {'int': 1403} |
| `chromeTabs` | {'int': 1403} |
| `chromeTabsProbedProfiles` | {'int': 1403} |
| `chromeUtilityPssKb` | {'int': 1403} |
| `desktopPssKb` | {'int': 1403} |
| `hostPssKb` | {'int': 1403} |
| `initMode` | {'str': 1403} |
| `kind` | {'str': 1403} |
| `memAvailableKb` | {'int': 1403} |
| `memTotalKb` | {'int': 1403} |
| `memoryTuning` | {'bool': 1403} |
| `otherPssKb` | {'int': 1403} |
| `processes` | {'int': 1403} |
| `pssFallbackProcesses` | {'int': 1403} |
| `pssShmemKb` | {'int': 1403} |
| `shmemKb` | {'int': 1403} |
| `systemdProcesses` | {'int': 1403} |
| `systemdPssKb` | {'int': 1403} |
| `tmpfsDevShmKb` | {'int': 1403} |
| `tmpfsOtherKb` | {'int': 1403} |
| `tmpfsRunKb` | {'int': 1403} |
| `tmpfsRunUserKb` | {'int': 1403} |
| `tmpfsTailnetKb` | {'int': 1403} |
| `tmpfsTotalUsedKb` | {'int': 1403} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1403} |
| `boundedLogPssKb` | {'int': 1403} |
| `boxNodeOtherPssKb` | {'int': 1403} |
| `boxSystemPssKb` | {'int': 1403} |
| `cookiePersistPssKb` | {'int': 1403} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1403} |
| `desktopOtherPssKb` | {'int': 1403} |
| `egressTunnelPssKb` | {'int': 1403} |
| `execDaemonPrimaryPssKb` | {'int': 1403} |
| `execDaemonWindowProcesses` | {'int': 1403} |
| `execDaemonWindowPssKb` | {'int': 1403} |
| `exitWatchPssKb` | {'int': 1403} |
| `kind` | {'str': 1403} |
| `memoryTuning` | {'bool': 1403} |
| `memoryWatchPssKb` | {'int': 1403} |
| `picomPssKb` | {'int': 1403} |
| `playwrightServerPssKb` | {'int': 1403} |
| `playwrightWorkerPssKb` | {'int': 1403} |
| `sandHostPssKb` | {'int': 1403} |
| `sessionSyncPssKb` | {'int': 1403} |
| `storeFusePssKb` | {'int': 1403} |
| `supervisorPssKb` | {'int': 1403} |
| `systemdJournaldPssKb` | {'int': 1403} |
| `systemdOtherPssKb` | {'int': 1403} |
| `trustAnchorsPssKb` | {'int': 1403} |
| `uaGovernorPssKb` | {'int': 1403} |
| `unrecognizedNodeProcesses` | {'int': 1403} |
| `unrecognizedNodePssKb` | {'int': 1403} |
| `unrecognizedOtherPssKb` | {'int': 1403} |
| `webBotAuthPssKb` | {'int': 1403} |
| `websockifyPssKb` | {'int': 1403} |
| `windowRouterPssKb` | {'int': 1403} |
| `x11vncPssKb` | {'int': 1403} |
| `xfcePanelPssKb` | {'int': 1403} |
| `xfwm4PssKb` | {'int': 1403} |
| `xvfbPssKb` | {'int': 1403} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 276} |
| `kind` | {'str': 276} |
| `source` | {'str': 276} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1403 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
