# sandbox_telemetry_parse — 2026-12-29 21:29:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2094775 lines=2978
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1352 |
| `process_role_sample` | 1352 |
| `store_fuse_start` | 266 |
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
| `chromeBrowserPssKb` | {'int': 1352} |
| `chromeGpuPssKb` | {'int': 1352} |
| `chromeOtherPssKb` | {'int': 1352} |
| `chromeProcesses` | {'int': 1352} |
| `chromeProfiles` | {'int': 1352} |
| `chromeRendererMaxPssKb` | {'int': 1352} |
| `chromeRendererPssKb` | {'int': 1352} |
| `chromeRenderers` | {'int': 1352} |
| `chromeTabs` | {'int': 1352} |
| `chromeTabsProbedProfiles` | {'int': 1352} |
| `chromeUtilityPssKb` | {'int': 1352} |
| `desktopPssKb` | {'int': 1352} |
| `hostPssKb` | {'int': 1352} |
| `initMode` | {'str': 1352} |
| `kind` | {'str': 1352} |
| `memAvailableKb` | {'int': 1352} |
| `memTotalKb` | {'int': 1352} |
| `memoryTuning` | {'bool': 1352} |
| `otherPssKb` | {'int': 1352} |
| `processes` | {'int': 1352} |
| `pssFallbackProcesses` | {'int': 1352} |
| `pssShmemKb` | {'int': 1352} |
| `shmemKb` | {'int': 1352} |
| `systemdProcesses` | {'int': 1352} |
| `systemdPssKb` | {'int': 1352} |
| `tmpfsDevShmKb` | {'int': 1352} |
| `tmpfsOtherKb` | {'int': 1352} |
| `tmpfsRunKb` | {'int': 1352} |
| `tmpfsRunUserKb` | {'int': 1352} |
| `tmpfsTailnetKb` | {'int': 1352} |
| `tmpfsTotalUsedKb` | {'int': 1352} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1352} |
| `boundedLogPssKb` | {'int': 1352} |
| `boxNodeOtherPssKb` | {'int': 1352} |
| `boxSystemPssKb` | {'int': 1352} |
| `cookiePersistPssKb` | {'int': 1352} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1352} |
| `desktopOtherPssKb` | {'int': 1352} |
| `egressTunnelPssKb` | {'int': 1352} |
| `execDaemonPrimaryPssKb` | {'int': 1352} |
| `execDaemonWindowProcesses` | {'int': 1352} |
| `execDaemonWindowPssKb` | {'int': 1352} |
| `exitWatchPssKb` | {'int': 1352} |
| `kind` | {'str': 1352} |
| `memoryTuning` | {'bool': 1352} |
| `memoryWatchPssKb` | {'int': 1352} |
| `picomPssKb` | {'int': 1352} |
| `playwrightServerPssKb` | {'int': 1352} |
| `playwrightWorkerPssKb` | {'int': 1352} |
| `sandHostPssKb` | {'int': 1352} |
| `sessionSyncPssKb` | {'int': 1352} |
| `storeFusePssKb` | {'int': 1352} |
| `supervisorPssKb` | {'int': 1352} |
| `systemdJournaldPssKb` | {'int': 1352} |
| `systemdOtherPssKb` | {'int': 1352} |
| `trustAnchorsPssKb` | {'int': 1352} |
| `uaGovernorPssKb` | {'int': 1352} |
| `unrecognizedNodeProcesses` | {'int': 1352} |
| `unrecognizedNodePssKb` | {'int': 1352} |
| `unrecognizedOtherPssKb` | {'int': 1352} |
| `webBotAuthPssKb` | {'int': 1352} |
| `websockifyPssKb` | {'int': 1352} |
| `windowRouterPssKb` | {'int': 1352} |
| `x11vncPssKb` | {'int': 1352} |
| `xfcePanelPssKb` | {'int': 1352} |
| `xfwm4PssKb` | {'int': 1352} |
| `xvfbPssKb` | {'int': 1352} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 266} |
| `kind` | {'str': 266} |
| `source` | {'str': 266} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1352 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
