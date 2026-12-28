# sandbox_telemetry_parse — 2026-12-28 18:26:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=279521 lines=405
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 180 |
| `process_role_sample` | 180 |
| `store_fuse_start` | 37 |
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
| `chromeBrowserPssKb` | {'int': 180} |
| `chromeGpuPssKb` | {'int': 180} |
| `chromeOtherPssKb` | {'int': 180} |
| `chromeProcesses` | {'int': 180} |
| `chromeProfiles` | {'int': 180} |
| `chromeRendererMaxPssKb` | {'int': 180} |
| `chromeRendererPssKb` | {'int': 180} |
| `chromeRenderers` | {'int': 180} |
| `chromeTabs` | {'int': 180} |
| `chromeTabsProbedProfiles` | {'int': 180} |
| `chromeUtilityPssKb` | {'int': 180} |
| `desktopPssKb` | {'int': 180} |
| `hostPssKb` | {'int': 180} |
| `initMode` | {'str': 180} |
| `kind` | {'str': 180} |
| `memAvailableKb` | {'int': 180} |
| `memTotalKb` | {'int': 180} |
| `memoryTuning` | {'bool': 180} |
| `otherPssKb` | {'int': 180} |
| `processes` | {'int': 180} |
| `pssFallbackProcesses` | {'int': 180} |
| `pssShmemKb` | {'int': 180} |
| `shmemKb` | {'int': 180} |
| `systemdProcesses` | {'int': 180} |
| `systemdPssKb` | {'int': 180} |
| `tmpfsDevShmKb` | {'int': 180} |
| `tmpfsOtherKb` | {'int': 180} |
| `tmpfsRunKb` | {'int': 180} |
| `tmpfsRunUserKb` | {'int': 180} |
| `tmpfsTailnetKb` | {'int': 180} |
| `tmpfsTotalUsedKb` | {'int': 180} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 180} |
| `boundedLogPssKb` | {'int': 180} |
| `boxNodeOtherPssKb` | {'int': 180} |
| `boxSystemPssKb` | {'int': 180} |
| `cookiePersistPssKb` | {'int': 180} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 180} |
| `desktopOtherPssKb` | {'int': 180} |
| `egressTunnelPssKb` | {'int': 180} |
| `execDaemonPrimaryPssKb` | {'int': 180} |
| `execDaemonWindowProcesses` | {'int': 180} |
| `execDaemonWindowPssKb` | {'int': 180} |
| `exitWatchPssKb` | {'int': 180} |
| `kind` | {'str': 180} |
| `memoryTuning` | {'bool': 180} |
| `memoryWatchPssKb` | {'int': 180} |
| `picomPssKb` | {'int': 180} |
| `playwrightServerPssKb` | {'int': 180} |
| `playwrightWorkerPssKb` | {'int': 180} |
| `sandHostPssKb` | {'int': 180} |
| `sessionSyncPssKb` | {'int': 180} |
| `storeFusePssKb` | {'int': 180} |
| `supervisorPssKb` | {'int': 180} |
| `systemdJournaldPssKb` | {'int': 180} |
| `systemdOtherPssKb` | {'int': 180} |
| `trustAnchorsPssKb` | {'int': 180} |
| `uaGovernorPssKb` | {'int': 180} |
| `unrecognizedNodeProcesses` | {'int': 180} |
| `unrecognizedNodePssKb` | {'int': 180} |
| `unrecognizedOtherPssKb` | {'int': 180} |
| `webBotAuthPssKb` | {'int': 180} |
| `websockifyPssKb` | {'int': 180} |
| `windowRouterPssKb` | {'int': 180} |
| `x11vncPssKb` | {'int': 180} |
| `xfcePanelPssKb` | {'int': 180} |
| `xfwm4PssKb` | {'int': 180} |
| `xvfbPssKb` | {'int': 180} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 37} |
| `kind` | {'str': 37} |
| `source` | {'str': 37} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=180 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
