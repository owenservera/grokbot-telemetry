# sandbox_telemetry_parse — 2026-12-29 02:56:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=853121 lines=1221
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 550 |
| `process_role_sample` | 550 |
| `store_fuse_start` | 113 |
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
| `chromeBrowserPssKb` | {'int': 550} |
| `chromeGpuPssKb` | {'int': 550} |
| `chromeOtherPssKb` | {'int': 550} |
| `chromeProcesses` | {'int': 550} |
| `chromeProfiles` | {'int': 550} |
| `chromeRendererMaxPssKb` | {'int': 550} |
| `chromeRendererPssKb` | {'int': 550} |
| `chromeRenderers` | {'int': 550} |
| `chromeTabs` | {'int': 550} |
| `chromeTabsProbedProfiles` | {'int': 550} |
| `chromeUtilityPssKb` | {'int': 550} |
| `desktopPssKb` | {'int': 550} |
| `hostPssKb` | {'int': 550} |
| `initMode` | {'str': 550} |
| `kind` | {'str': 550} |
| `memAvailableKb` | {'int': 550} |
| `memTotalKb` | {'int': 550} |
| `memoryTuning` | {'bool': 550} |
| `otherPssKb` | {'int': 550} |
| `processes` | {'int': 550} |
| `pssFallbackProcesses` | {'int': 550} |
| `pssShmemKb` | {'int': 550} |
| `shmemKb` | {'int': 550} |
| `systemdProcesses` | {'int': 550} |
| `systemdPssKb` | {'int': 550} |
| `tmpfsDevShmKb` | {'int': 550} |
| `tmpfsOtherKb` | {'int': 550} |
| `tmpfsRunKb` | {'int': 550} |
| `tmpfsRunUserKb` | {'int': 550} |
| `tmpfsTailnetKb` | {'int': 550} |
| `tmpfsTotalUsedKb` | {'int': 550} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 550} |
| `boundedLogPssKb` | {'int': 550} |
| `boxNodeOtherPssKb` | {'int': 550} |
| `boxSystemPssKb` | {'int': 550} |
| `cookiePersistPssKb` | {'int': 550} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 550} |
| `desktopOtherPssKb` | {'int': 550} |
| `egressTunnelPssKb` | {'int': 550} |
| `execDaemonPrimaryPssKb` | {'int': 550} |
| `execDaemonWindowProcesses` | {'int': 550} |
| `execDaemonWindowPssKb` | {'int': 550} |
| `exitWatchPssKb` | {'int': 550} |
| `kind` | {'str': 550} |
| `memoryTuning` | {'bool': 550} |
| `memoryWatchPssKb` | {'int': 550} |
| `picomPssKb` | {'int': 550} |
| `playwrightServerPssKb` | {'int': 550} |
| `playwrightWorkerPssKb` | {'int': 550} |
| `sandHostPssKb` | {'int': 550} |
| `sessionSyncPssKb` | {'int': 550} |
| `storeFusePssKb` | {'int': 550} |
| `supervisorPssKb` | {'int': 550} |
| `systemdJournaldPssKb` | {'int': 550} |
| `systemdOtherPssKb` | {'int': 550} |
| `trustAnchorsPssKb` | {'int': 550} |
| `uaGovernorPssKb` | {'int': 550} |
| `unrecognizedNodeProcesses` | {'int': 550} |
| `unrecognizedNodePssKb` | {'int': 550} |
| `unrecognizedOtherPssKb` | {'int': 550} |
| `webBotAuthPssKb` | {'int': 550} |
| `websockifyPssKb` | {'int': 550} |
| `windowRouterPssKb` | {'int': 550} |
| `x11vncPssKb` | {'int': 550} |
| `xfcePanelPssKb` | {'int': 550} |
| `xfwm4PssKb` | {'int': 550} |
| `xvfbPssKb` | {'int': 550} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 113} |
| `kind` | {'str': 113} |
| `source` | {'str': 113} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=550 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
