# sandbox_telemetry_parse — 2026-12-30 04:50:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2572000 lines=3656
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1660 |
| `process_role_sample` | 1660 |
| `store_fuse_start` | 328 |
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
| `chromeBrowserPssKb` | {'int': 1660} |
| `chromeGpuPssKb` | {'int': 1660} |
| `chromeOtherPssKb` | {'int': 1660} |
| `chromeProcesses` | {'int': 1660} |
| `chromeProfiles` | {'int': 1660} |
| `chromeRendererMaxPssKb` | {'int': 1660} |
| `chromeRendererPssKb` | {'int': 1660} |
| `chromeRenderers` | {'int': 1660} |
| `chromeTabs` | {'int': 1660} |
| `chromeTabsProbedProfiles` | {'int': 1660} |
| `chromeUtilityPssKb` | {'int': 1660} |
| `desktopPssKb` | {'int': 1660} |
| `hostPssKb` | {'int': 1660} |
| `initMode` | {'str': 1660} |
| `kind` | {'str': 1660} |
| `memAvailableKb` | {'int': 1660} |
| `memTotalKb` | {'int': 1660} |
| `memoryTuning` | {'bool': 1660} |
| `otherPssKb` | {'int': 1660} |
| `processes` | {'int': 1660} |
| `pssFallbackProcesses` | {'int': 1660} |
| `pssShmemKb` | {'int': 1660} |
| `shmemKb` | {'int': 1660} |
| `systemdProcesses` | {'int': 1660} |
| `systemdPssKb` | {'int': 1660} |
| `tmpfsDevShmKb` | {'int': 1660} |
| `tmpfsOtherKb` | {'int': 1660} |
| `tmpfsRunKb` | {'int': 1660} |
| `tmpfsRunUserKb` | {'int': 1660} |
| `tmpfsTailnetKb` | {'int': 1660} |
| `tmpfsTotalUsedKb` | {'int': 1660} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1660} |
| `boundedLogPssKb` | {'int': 1660} |
| `boxNodeOtherPssKb` | {'int': 1660} |
| `boxSystemPssKb` | {'int': 1660} |
| `cookiePersistPssKb` | {'int': 1660} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1660} |
| `desktopOtherPssKb` | {'int': 1660} |
| `egressTunnelPssKb` | {'int': 1660} |
| `execDaemonPrimaryPssKb` | {'int': 1660} |
| `execDaemonWindowProcesses` | {'int': 1660} |
| `execDaemonWindowPssKb` | {'int': 1660} |
| `exitWatchPssKb` | {'int': 1660} |
| `kind` | {'str': 1660} |
| `memoryTuning` | {'bool': 1660} |
| `memoryWatchPssKb` | {'int': 1660} |
| `picomPssKb` | {'int': 1660} |
| `playwrightServerPssKb` | {'int': 1660} |
| `playwrightWorkerPssKb` | {'int': 1660} |
| `sandHostPssKb` | {'int': 1660} |
| `sessionSyncPssKb` | {'int': 1660} |
| `storeFusePssKb` | {'int': 1660} |
| `supervisorPssKb` | {'int': 1660} |
| `systemdJournaldPssKb` | {'int': 1660} |
| `systemdOtherPssKb` | {'int': 1660} |
| `trustAnchorsPssKb` | {'int': 1660} |
| `uaGovernorPssKb` | {'int': 1660} |
| `unrecognizedNodeProcesses` | {'int': 1660} |
| `unrecognizedNodePssKb` | {'int': 1660} |
| `unrecognizedOtherPssKb` | {'int': 1660} |
| `webBotAuthPssKb` | {'int': 1660} |
| `websockifyPssKb` | {'int': 1660} |
| `windowRouterPssKb` | {'int': 1660} |
| `x11vncPssKb` | {'int': 1660} |
| `xfcePanelPssKb` | {'int': 1660} |
| `xfwm4PssKb` | {'int': 1660} |
| `xvfbPssKb` | {'int': 1660} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 328} |
| `kind` | {'str': 328} |
| `source` | {'str': 328} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1660 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
