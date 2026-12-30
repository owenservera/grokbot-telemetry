# sandbox_telemetry_parse — 2026-12-30 22:54:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3777559 lines=5371
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2438 |
| `process_role_sample` | 2438 |
| `store_fuse_start` | 483 |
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
| `chromeBrowserPssKb` | {'int': 2438} |
| `chromeGpuPssKb` | {'int': 2438} |
| `chromeOtherPssKb` | {'int': 2438} |
| `chromeProcesses` | {'int': 2438} |
| `chromeProfiles` | {'int': 2438} |
| `chromeRendererMaxPssKb` | {'int': 2438} |
| `chromeRendererPssKb` | {'int': 2438} |
| `chromeRenderers` | {'int': 2438} |
| `chromeTabs` | {'int': 2438} |
| `chromeTabsProbedProfiles` | {'int': 2438} |
| `chromeUtilityPssKb` | {'int': 2438} |
| `desktopPssKb` | {'int': 2438} |
| `hostPssKb` | {'int': 2438} |
| `initMode` | {'str': 2438} |
| `kind` | {'str': 2438} |
| `memAvailableKb` | {'int': 2438} |
| `memTotalKb` | {'int': 2438} |
| `memoryTuning` | {'bool': 2438} |
| `otherPssKb` | {'int': 2438} |
| `processes` | {'int': 2438} |
| `pssFallbackProcesses` | {'int': 2438} |
| `pssShmemKb` | {'int': 2438} |
| `shmemKb` | {'int': 2438} |
| `systemdProcesses` | {'int': 2438} |
| `systemdPssKb` | {'int': 2438} |
| `tmpfsDevShmKb` | {'int': 2438} |
| `tmpfsOtherKb` | {'int': 2438} |
| `tmpfsRunKb` | {'int': 2438} |
| `tmpfsRunUserKb` | {'int': 2438} |
| `tmpfsTailnetKb` | {'int': 2438} |
| `tmpfsTotalUsedKb` | {'int': 2438} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2438} |
| `boundedLogPssKb` | {'int': 2438} |
| `boxNodeOtherPssKb` | {'int': 2438} |
| `boxSystemPssKb` | {'int': 2438} |
| `cookiePersistPssKb` | {'int': 2438} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2438} |
| `desktopOtherPssKb` | {'int': 2438} |
| `egressTunnelPssKb` | {'int': 2438} |
| `execDaemonPrimaryPssKb` | {'int': 2438} |
| `execDaemonWindowProcesses` | {'int': 2438} |
| `execDaemonWindowPssKb` | {'int': 2438} |
| `exitWatchPssKb` | {'int': 2438} |
| `kind` | {'str': 2438} |
| `memoryTuning` | {'bool': 2438} |
| `memoryWatchPssKb` | {'int': 2438} |
| `picomPssKb` | {'int': 2438} |
| `playwrightServerPssKb` | {'int': 2438} |
| `playwrightWorkerPssKb` | {'int': 2438} |
| `sandHostPssKb` | {'int': 2438} |
| `sessionSyncPssKb` | {'int': 2438} |
| `storeFusePssKb` | {'int': 2438} |
| `supervisorPssKb` | {'int': 2438} |
| `systemdJournaldPssKb` | {'int': 2438} |
| `systemdOtherPssKb` | {'int': 2438} |
| `trustAnchorsPssKb` | {'int': 2438} |
| `uaGovernorPssKb` | {'int': 2438} |
| `unrecognizedNodeProcesses` | {'int': 2438} |
| `unrecognizedNodePssKb` | {'int': 2438} |
| `unrecognizedOtherPssKb` | {'int': 2438} |
| `webBotAuthPssKb` | {'int': 2438} |
| `websockifyPssKb` | {'int': 2438} |
| `windowRouterPssKb` | {'int': 2438} |
| `x11vncPssKb` | {'int': 2438} |
| `xfcePanelPssKb` | {'int': 2438} |
| `xfwm4PssKb` | {'int': 2438} |
| `xvfbPssKb` | {'int': 2438} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 483} |
| `kind` | {'str': 483} |
| `source` | {'str': 483} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2438 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
