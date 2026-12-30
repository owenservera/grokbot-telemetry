# sandbox_telemetry_parse — 2026-12-30 17:48:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3439364 lines=4886
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2220 |
| `process_role_sample` | 2220 |
| `store_fuse_start` | 438 |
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
| `chromeBrowserPssKb` | {'int': 2220} |
| `chromeGpuPssKb` | {'int': 2220} |
| `chromeOtherPssKb` | {'int': 2220} |
| `chromeProcesses` | {'int': 2220} |
| `chromeProfiles` | {'int': 2220} |
| `chromeRendererMaxPssKb` | {'int': 2220} |
| `chromeRendererPssKb` | {'int': 2220} |
| `chromeRenderers` | {'int': 2220} |
| `chromeTabs` | {'int': 2220} |
| `chromeTabsProbedProfiles` | {'int': 2220} |
| `chromeUtilityPssKb` | {'int': 2220} |
| `desktopPssKb` | {'int': 2220} |
| `hostPssKb` | {'int': 2220} |
| `initMode` | {'str': 2220} |
| `kind` | {'str': 2220} |
| `memAvailableKb` | {'int': 2220} |
| `memTotalKb` | {'int': 2220} |
| `memoryTuning` | {'bool': 2220} |
| `otherPssKb` | {'int': 2220} |
| `processes` | {'int': 2220} |
| `pssFallbackProcesses` | {'int': 2220} |
| `pssShmemKb` | {'int': 2220} |
| `shmemKb` | {'int': 2220} |
| `systemdProcesses` | {'int': 2220} |
| `systemdPssKb` | {'int': 2220} |
| `tmpfsDevShmKb` | {'int': 2220} |
| `tmpfsOtherKb` | {'int': 2220} |
| `tmpfsRunKb` | {'int': 2220} |
| `tmpfsRunUserKb` | {'int': 2220} |
| `tmpfsTailnetKb` | {'int': 2220} |
| `tmpfsTotalUsedKb` | {'int': 2220} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2220} |
| `boundedLogPssKb` | {'int': 2220} |
| `boxNodeOtherPssKb` | {'int': 2220} |
| `boxSystemPssKb` | {'int': 2220} |
| `cookiePersistPssKb` | {'int': 2220} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2220} |
| `desktopOtherPssKb` | {'int': 2220} |
| `egressTunnelPssKb` | {'int': 2220} |
| `execDaemonPrimaryPssKb` | {'int': 2220} |
| `execDaemonWindowProcesses` | {'int': 2220} |
| `execDaemonWindowPssKb` | {'int': 2220} |
| `exitWatchPssKb` | {'int': 2220} |
| `kind` | {'str': 2220} |
| `memoryTuning` | {'bool': 2220} |
| `memoryWatchPssKb` | {'int': 2220} |
| `picomPssKb` | {'int': 2220} |
| `playwrightServerPssKb` | {'int': 2220} |
| `playwrightWorkerPssKb` | {'int': 2220} |
| `sandHostPssKb` | {'int': 2220} |
| `sessionSyncPssKb` | {'int': 2220} |
| `storeFusePssKb` | {'int': 2220} |
| `supervisorPssKb` | {'int': 2220} |
| `systemdJournaldPssKb` | {'int': 2220} |
| `systemdOtherPssKb` | {'int': 2220} |
| `trustAnchorsPssKb` | {'int': 2220} |
| `uaGovernorPssKb` | {'int': 2220} |
| `unrecognizedNodeProcesses` | {'int': 2220} |
| `unrecognizedNodePssKb` | {'int': 2220} |
| `unrecognizedOtherPssKb` | {'int': 2220} |
| `webBotAuthPssKb` | {'int': 2220} |
| `websockifyPssKb` | {'int': 2220} |
| `windowRouterPssKb` | {'int': 2220} |
| `x11vncPssKb` | {'int': 2220} |
| `xfcePanelPssKb` | {'int': 2220} |
| `xfwm4PssKb` | {'int': 2220} |
| `xvfbPssKb` | {'int': 2220} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 438} |
| `kind` | {'str': 438} |
| `source` | {'str': 438} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2220 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
