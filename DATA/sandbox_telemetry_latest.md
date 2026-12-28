# sandbox_telemetry_parse — 2026-12-29 00:20:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=679498 lines=976
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 438 |
| `process_role_sample` | 438 |
| `store_fuse_start` | 92 |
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
| `chromeBrowserPssKb` | {'int': 438} |
| `chromeGpuPssKb` | {'int': 438} |
| `chromeOtherPssKb` | {'int': 438} |
| `chromeProcesses` | {'int': 438} |
| `chromeProfiles` | {'int': 438} |
| `chromeRendererMaxPssKb` | {'int': 438} |
| `chromeRendererPssKb` | {'int': 438} |
| `chromeRenderers` | {'int': 438} |
| `chromeTabs` | {'int': 438} |
| `chromeTabsProbedProfiles` | {'int': 438} |
| `chromeUtilityPssKb` | {'int': 438} |
| `desktopPssKb` | {'int': 438} |
| `hostPssKb` | {'int': 438} |
| `initMode` | {'str': 438} |
| `kind` | {'str': 438} |
| `memAvailableKb` | {'int': 438} |
| `memTotalKb` | {'int': 438} |
| `memoryTuning` | {'bool': 438} |
| `otherPssKb` | {'int': 438} |
| `processes` | {'int': 438} |
| `pssFallbackProcesses` | {'int': 438} |
| `pssShmemKb` | {'int': 438} |
| `shmemKb` | {'int': 438} |
| `systemdProcesses` | {'int': 438} |
| `systemdPssKb` | {'int': 438} |
| `tmpfsDevShmKb` | {'int': 438} |
| `tmpfsOtherKb` | {'int': 438} |
| `tmpfsRunKb` | {'int': 438} |
| `tmpfsRunUserKb` | {'int': 438} |
| `tmpfsTailnetKb` | {'int': 438} |
| `tmpfsTotalUsedKb` | {'int': 438} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 438} |
| `boundedLogPssKb` | {'int': 438} |
| `boxNodeOtherPssKb` | {'int': 438} |
| `boxSystemPssKb` | {'int': 438} |
| `cookiePersistPssKb` | {'int': 438} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 438} |
| `desktopOtherPssKb` | {'int': 438} |
| `egressTunnelPssKb` | {'int': 438} |
| `execDaemonPrimaryPssKb` | {'int': 438} |
| `execDaemonWindowProcesses` | {'int': 438} |
| `execDaemonWindowPssKb` | {'int': 438} |
| `exitWatchPssKb` | {'int': 438} |
| `kind` | {'str': 438} |
| `memoryTuning` | {'bool': 438} |
| `memoryWatchPssKb` | {'int': 438} |
| `picomPssKb` | {'int': 438} |
| `playwrightServerPssKb` | {'int': 438} |
| `playwrightWorkerPssKb` | {'int': 438} |
| `sandHostPssKb` | {'int': 438} |
| `sessionSyncPssKb` | {'int': 438} |
| `storeFusePssKb` | {'int': 438} |
| `supervisorPssKb` | {'int': 438} |
| `systemdJournaldPssKb` | {'int': 438} |
| `systemdOtherPssKb` | {'int': 438} |
| `trustAnchorsPssKb` | {'int': 438} |
| `uaGovernorPssKb` | {'int': 438} |
| `unrecognizedNodeProcesses` | {'int': 438} |
| `unrecognizedNodePssKb` | {'int': 438} |
| `unrecognizedOtherPssKb` | {'int': 438} |
| `webBotAuthPssKb` | {'int': 438} |
| `websockifyPssKb` | {'int': 438} |
| `windowRouterPssKb` | {'int': 438} |
| `x11vncPssKb` | {'int': 438} |
| `xfcePanelPssKb` | {'int': 438} |
| `xfwm4PssKb` | {'int': 438} |
| `xvfbPssKb` | {'int': 438} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 92} |
| `kind` | {'str': 92} |
| `source` | {'str': 92} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=438 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
