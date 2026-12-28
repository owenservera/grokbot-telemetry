# sandbox_telemetry_parse — 2026-12-28 21:56:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=509007 lines=733
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 328 |
| `process_role_sample` | 328 |
| `store_fuse_start` | 69 |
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
| `chromeBrowserPssKb` | {'int': 328} |
| `chromeGpuPssKb` | {'int': 328} |
| `chromeOtherPssKb` | {'int': 328} |
| `chromeProcesses` | {'int': 328} |
| `chromeProfiles` | {'int': 328} |
| `chromeRendererMaxPssKb` | {'int': 328} |
| `chromeRendererPssKb` | {'int': 328} |
| `chromeRenderers` | {'int': 328} |
| `chromeTabs` | {'int': 328} |
| `chromeTabsProbedProfiles` | {'int': 328} |
| `chromeUtilityPssKb` | {'int': 328} |
| `desktopPssKb` | {'int': 328} |
| `hostPssKb` | {'int': 328} |
| `initMode` | {'str': 328} |
| `kind` | {'str': 328} |
| `memAvailableKb` | {'int': 328} |
| `memTotalKb` | {'int': 328} |
| `memoryTuning` | {'bool': 328} |
| `otherPssKb` | {'int': 328} |
| `processes` | {'int': 328} |
| `pssFallbackProcesses` | {'int': 328} |
| `pssShmemKb` | {'int': 328} |
| `shmemKb` | {'int': 328} |
| `systemdProcesses` | {'int': 328} |
| `systemdPssKb` | {'int': 328} |
| `tmpfsDevShmKb` | {'int': 328} |
| `tmpfsOtherKb` | {'int': 328} |
| `tmpfsRunKb` | {'int': 328} |
| `tmpfsRunUserKb` | {'int': 328} |
| `tmpfsTailnetKb` | {'int': 328} |
| `tmpfsTotalUsedKb` | {'int': 328} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 328} |
| `boundedLogPssKb` | {'int': 328} |
| `boxNodeOtherPssKb` | {'int': 328} |
| `boxSystemPssKb` | {'int': 328} |
| `cookiePersistPssKb` | {'int': 328} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 328} |
| `desktopOtherPssKb` | {'int': 328} |
| `egressTunnelPssKb` | {'int': 328} |
| `execDaemonPrimaryPssKb` | {'int': 328} |
| `execDaemonWindowProcesses` | {'int': 328} |
| `execDaemonWindowPssKb` | {'int': 328} |
| `exitWatchPssKb` | {'int': 328} |
| `kind` | {'str': 328} |
| `memoryTuning` | {'bool': 328} |
| `memoryWatchPssKb` | {'int': 328} |
| `picomPssKb` | {'int': 328} |
| `playwrightServerPssKb` | {'int': 328} |
| `playwrightWorkerPssKb` | {'int': 328} |
| `sandHostPssKb` | {'int': 328} |
| `sessionSyncPssKb` | {'int': 328} |
| `storeFusePssKb` | {'int': 328} |
| `supervisorPssKb` | {'int': 328} |
| `systemdJournaldPssKb` | {'int': 328} |
| `systemdOtherPssKb` | {'int': 328} |
| `trustAnchorsPssKb` | {'int': 328} |
| `uaGovernorPssKb` | {'int': 328} |
| `unrecognizedNodeProcesses` | {'int': 328} |
| `unrecognizedNodePssKb` | {'int': 328} |
| `unrecognizedOtherPssKb` | {'int': 328} |
| `webBotAuthPssKb` | {'int': 328} |
| `websockifyPssKb` | {'int': 328} |
| `windowRouterPssKb` | {'int': 328} |
| `x11vncPssKb` | {'int': 328} |
| `xfcePanelPssKb` | {'int': 328} |
| `xfwm4PssKb` | {'int': 328} |
| `xvfbPssKb` | {'int': 328} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 69} |
| `kind` | {'str': 69} |
| `source` | {'str': 69} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=328 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
