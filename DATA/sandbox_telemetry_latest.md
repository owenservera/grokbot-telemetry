# sandbox_telemetry_parse — 2026-12-28 21:19:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=467189 lines=674
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 301 |
| `process_role_sample` | 301 |
| `store_fuse_start` | 64 |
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
| `chromeBrowserPssKb` | {'int': 301} |
| `chromeGpuPssKb` | {'int': 301} |
| `chromeOtherPssKb` | {'int': 301} |
| `chromeProcesses` | {'int': 301} |
| `chromeProfiles` | {'int': 301} |
| `chromeRendererMaxPssKb` | {'int': 301} |
| `chromeRendererPssKb` | {'int': 301} |
| `chromeRenderers` | {'int': 301} |
| `chromeTabs` | {'int': 301} |
| `chromeTabsProbedProfiles` | {'int': 301} |
| `chromeUtilityPssKb` | {'int': 301} |
| `desktopPssKb` | {'int': 301} |
| `hostPssKb` | {'int': 301} |
| `initMode` | {'str': 301} |
| `kind` | {'str': 301} |
| `memAvailableKb` | {'int': 301} |
| `memTotalKb` | {'int': 301} |
| `memoryTuning` | {'bool': 301} |
| `otherPssKb` | {'int': 301} |
| `processes` | {'int': 301} |
| `pssFallbackProcesses` | {'int': 301} |
| `pssShmemKb` | {'int': 301} |
| `shmemKb` | {'int': 301} |
| `systemdProcesses` | {'int': 301} |
| `systemdPssKb` | {'int': 301} |
| `tmpfsDevShmKb` | {'int': 301} |
| `tmpfsOtherKb` | {'int': 301} |
| `tmpfsRunKb` | {'int': 301} |
| `tmpfsRunUserKb` | {'int': 301} |
| `tmpfsTailnetKb` | {'int': 301} |
| `tmpfsTotalUsedKb` | {'int': 301} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 301} |
| `boundedLogPssKb` | {'int': 301} |
| `boxNodeOtherPssKb` | {'int': 301} |
| `boxSystemPssKb` | {'int': 301} |
| `cookiePersistPssKb` | {'int': 301} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 301} |
| `desktopOtherPssKb` | {'int': 301} |
| `egressTunnelPssKb` | {'int': 301} |
| `execDaemonPrimaryPssKb` | {'int': 301} |
| `execDaemonWindowProcesses` | {'int': 301} |
| `execDaemonWindowPssKb` | {'int': 301} |
| `exitWatchPssKb` | {'int': 301} |
| `kind` | {'str': 301} |
| `memoryTuning` | {'bool': 301} |
| `memoryWatchPssKb` | {'int': 301} |
| `picomPssKb` | {'int': 301} |
| `playwrightServerPssKb` | {'int': 301} |
| `playwrightWorkerPssKb` | {'int': 301} |
| `sandHostPssKb` | {'int': 301} |
| `sessionSyncPssKb` | {'int': 301} |
| `storeFusePssKb` | {'int': 301} |
| `supervisorPssKb` | {'int': 301} |
| `systemdJournaldPssKb` | {'int': 301} |
| `systemdOtherPssKb` | {'int': 301} |
| `trustAnchorsPssKb` | {'int': 301} |
| `uaGovernorPssKb` | {'int': 301} |
| `unrecognizedNodeProcesses` | {'int': 301} |
| `unrecognizedNodePssKb` | {'int': 301} |
| `unrecognizedOtherPssKb` | {'int': 301} |
| `webBotAuthPssKb` | {'int': 301} |
| `websockifyPssKb` | {'int': 301} |
| `windowRouterPssKb` | {'int': 301} |
| `x11vncPssKb` | {'int': 301} |
| `xfcePanelPssKb` | {'int': 301} |
| `xfwm4PssKb` | {'int': 301} |
| `xvfbPssKb` | {'int': 301} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 64} |
| `kind` | {'str': 64} |
| `source` | {'str': 64} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=301 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
