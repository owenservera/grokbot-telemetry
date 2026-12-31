# sandbox_telemetry_parse — 2026-12-31 12:29:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4658055 lines=6628
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3006 |
| `process_role_sample` | 3006 |
| `store_fuse_start` | 604 |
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
| `chromeBrowserPssKb` | {'int': 3006} |
| `chromeGpuPssKb` | {'int': 3006} |
| `chromeOtherPssKb` | {'int': 3006} |
| `chromeProcesses` | {'int': 3006} |
| `chromeProfiles` | {'int': 3006} |
| `chromeRendererMaxPssKb` | {'int': 3006} |
| `chromeRendererPssKb` | {'int': 3006} |
| `chromeRenderers` | {'int': 3006} |
| `chromeTabs` | {'int': 3006} |
| `chromeTabsProbedProfiles` | {'int': 3006} |
| `chromeUtilityPssKb` | {'int': 3006} |
| `desktopPssKb` | {'int': 3006} |
| `hostPssKb` | {'int': 3006} |
| `initMode` | {'str': 3006} |
| `kind` | {'str': 3006} |
| `memAvailableKb` | {'int': 3006} |
| `memTotalKb` | {'int': 3006} |
| `memoryTuning` | {'bool': 3006} |
| `otherPssKb` | {'int': 3006} |
| `processes` | {'int': 3006} |
| `pssFallbackProcesses` | {'int': 3006} |
| `pssShmemKb` | {'int': 3006} |
| `shmemKb` | {'int': 3006} |
| `systemdProcesses` | {'int': 3006} |
| `systemdPssKb` | {'int': 3006} |
| `tmpfsDevShmKb` | {'int': 3006} |
| `tmpfsOtherKb` | {'int': 3006} |
| `tmpfsRunKb` | {'int': 3006} |
| `tmpfsRunUserKb` | {'int': 3006} |
| `tmpfsTailnetKb` | {'int': 3006} |
| `tmpfsTotalUsedKb` | {'int': 3006} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3006} |
| `boundedLogPssKb` | {'int': 3006} |
| `boxNodeOtherPssKb` | {'int': 3006} |
| `boxSystemPssKb` | {'int': 3006} |
| `cookiePersistPssKb` | {'int': 3006} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3006} |
| `desktopOtherPssKb` | {'int': 3006} |
| `egressTunnelPssKb` | {'int': 3006} |
| `execDaemonPrimaryPssKb` | {'int': 3006} |
| `execDaemonWindowProcesses` | {'int': 3006} |
| `execDaemonWindowPssKb` | {'int': 3006} |
| `exitWatchPssKb` | {'int': 3006} |
| `kind` | {'str': 3006} |
| `memoryTuning` | {'bool': 3006} |
| `memoryWatchPssKb` | {'int': 3006} |
| `picomPssKb` | {'int': 3006} |
| `playwrightServerPssKb` | {'int': 3006} |
| `playwrightWorkerPssKb` | {'int': 3006} |
| `sandHostPssKb` | {'int': 3006} |
| `sessionSyncPssKb` | {'int': 3006} |
| `storeFusePssKb` | {'int': 3006} |
| `supervisorPssKb` | {'int': 3006} |
| `systemdJournaldPssKb` | {'int': 3006} |
| `systemdOtherPssKb` | {'int': 3006} |
| `trustAnchorsPssKb` | {'int': 3006} |
| `uaGovernorPssKb` | {'int': 3006} |
| `unrecognizedNodeProcesses` | {'int': 3006} |
| `unrecognizedNodePssKb` | {'int': 3006} |
| `unrecognizedOtherPssKb` | {'int': 3006} |
| `webBotAuthPssKb` | {'int': 3006} |
| `websockifyPssKb` | {'int': 3006} |
| `windowRouterPssKb` | {'int': 3006} |
| `x11vncPssKb` | {'int': 3006} |
| `xfcePanelPssKb` | {'int': 3006} |
| `xfwm4PssKb` | {'int': 3006} |
| `xvfbPssKb` | {'int': 3006} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 604} |
| `kind` | {'str': 604} |
| `source` | {'str': 604} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3006 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
