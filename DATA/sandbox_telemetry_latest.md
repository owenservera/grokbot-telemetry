# sandbox_telemetry_parse — 2026-12-28 22:09:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=521496 lines=752
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 336 |
| `process_role_sample` | 336 |
| `store_fuse_start` | 72 |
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
| `chromeBrowserPssKb` | {'int': 336} |
| `chromeGpuPssKb` | {'int': 336} |
| `chromeOtherPssKb` | {'int': 336} |
| `chromeProcesses` | {'int': 336} |
| `chromeProfiles` | {'int': 336} |
| `chromeRendererMaxPssKb` | {'int': 336} |
| `chromeRendererPssKb` | {'int': 336} |
| `chromeRenderers` | {'int': 336} |
| `chromeTabs` | {'int': 336} |
| `chromeTabsProbedProfiles` | {'int': 336} |
| `chromeUtilityPssKb` | {'int': 336} |
| `desktopPssKb` | {'int': 336} |
| `hostPssKb` | {'int': 336} |
| `initMode` | {'str': 336} |
| `kind` | {'str': 336} |
| `memAvailableKb` | {'int': 336} |
| `memTotalKb` | {'int': 336} |
| `memoryTuning` | {'bool': 336} |
| `otherPssKb` | {'int': 336} |
| `processes` | {'int': 336} |
| `pssFallbackProcesses` | {'int': 336} |
| `pssShmemKb` | {'int': 336} |
| `shmemKb` | {'int': 336} |
| `systemdProcesses` | {'int': 336} |
| `systemdPssKb` | {'int': 336} |
| `tmpfsDevShmKb` | {'int': 336} |
| `tmpfsOtherKb` | {'int': 336} |
| `tmpfsRunKb` | {'int': 336} |
| `tmpfsRunUserKb` | {'int': 336} |
| `tmpfsTailnetKb` | {'int': 336} |
| `tmpfsTotalUsedKb` | {'int': 336} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 336} |
| `boundedLogPssKb` | {'int': 336} |
| `boxNodeOtherPssKb` | {'int': 336} |
| `boxSystemPssKb` | {'int': 336} |
| `cookiePersistPssKb` | {'int': 336} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 336} |
| `desktopOtherPssKb` | {'int': 336} |
| `egressTunnelPssKb` | {'int': 336} |
| `execDaemonPrimaryPssKb` | {'int': 336} |
| `execDaemonWindowProcesses` | {'int': 336} |
| `execDaemonWindowPssKb` | {'int': 336} |
| `exitWatchPssKb` | {'int': 336} |
| `kind` | {'str': 336} |
| `memoryTuning` | {'bool': 336} |
| `memoryWatchPssKb` | {'int': 336} |
| `picomPssKb` | {'int': 336} |
| `playwrightServerPssKb` | {'int': 336} |
| `playwrightWorkerPssKb` | {'int': 336} |
| `sandHostPssKb` | {'int': 336} |
| `sessionSyncPssKb` | {'int': 336} |
| `storeFusePssKb` | {'int': 336} |
| `supervisorPssKb` | {'int': 336} |
| `systemdJournaldPssKb` | {'int': 336} |
| `systemdOtherPssKb` | {'int': 336} |
| `trustAnchorsPssKb` | {'int': 336} |
| `uaGovernorPssKb` | {'int': 336} |
| `unrecognizedNodeProcesses` | {'int': 336} |
| `unrecognizedNodePssKb` | {'int': 336} |
| `unrecognizedOtherPssKb` | {'int': 336} |
| `webBotAuthPssKb` | {'int': 336} |
| `websockifyPssKb` | {'int': 336} |
| `windowRouterPssKb` | {'int': 336} |
| `x11vncPssKb` | {'int': 336} |
| `xfcePanelPssKb` | {'int': 336} |
| `xfwm4PssKb` | {'int': 336} |
| `xvfbPssKb` | {'int': 336} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 72} |
| `kind` | {'str': 72} |
| `source` | {'str': 72} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=336 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
