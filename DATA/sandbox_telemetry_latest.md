# sandbox_telemetry_parse — 2026-12-31 22:46:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5299555 lines=7560
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3419 |
| `process_role_sample` | 3419 |
| `store_fuse_start` | 710 |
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
| `chromeBrowserPssKb` | {'int': 3419} |
| `chromeGpuPssKb` | {'int': 3419} |
| `chromeOtherPssKb` | {'int': 3419} |
| `chromeProcesses` | {'int': 3419} |
| `chromeProfiles` | {'int': 3419} |
| `chromeRendererMaxPssKb` | {'int': 3419} |
| `chromeRendererPssKb` | {'int': 3419} |
| `chromeRenderers` | {'int': 3419} |
| `chromeTabs` | {'int': 3419} |
| `chromeTabsProbedProfiles` | {'int': 3419} |
| `chromeUtilityPssKb` | {'int': 3419} |
| `desktopPssKb` | {'int': 3419} |
| `hostPssKb` | {'int': 3419} |
| `initMode` | {'str': 3419} |
| `kind` | {'str': 3419} |
| `memAvailableKb` | {'int': 3419} |
| `memTotalKb` | {'int': 3419} |
| `memoryTuning` | {'bool': 3419} |
| `otherPssKb` | {'int': 3419} |
| `processes` | {'int': 3419} |
| `pssFallbackProcesses` | {'int': 3419} |
| `pssShmemKb` | {'int': 3419} |
| `shmemKb` | {'int': 3419} |
| `systemdProcesses` | {'int': 3419} |
| `systemdPssKb` | {'int': 3419} |
| `tmpfsDevShmKb` | {'int': 3419} |
| `tmpfsOtherKb` | {'int': 3419} |
| `tmpfsRunKb` | {'int': 3419} |
| `tmpfsRunUserKb` | {'int': 3419} |
| `tmpfsTailnetKb` | {'int': 3419} |
| `tmpfsTotalUsedKb` | {'int': 3419} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3419} |
| `boundedLogPssKb` | {'int': 3419} |
| `boxNodeOtherPssKb` | {'int': 3419} |
| `boxSystemPssKb` | {'int': 3419} |
| `cookiePersistPssKb` | {'int': 3419} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3419} |
| `desktopOtherPssKb` | {'int': 3419} |
| `egressTunnelPssKb` | {'int': 3419} |
| `execDaemonPrimaryPssKb` | {'int': 3419} |
| `execDaemonWindowProcesses` | {'int': 3419} |
| `execDaemonWindowPssKb` | {'int': 3419} |
| `exitWatchPssKb` | {'int': 3419} |
| `kind` | {'str': 3419} |
| `memoryTuning` | {'bool': 3419} |
| `memoryWatchPssKb` | {'int': 3419} |
| `picomPssKb` | {'int': 3419} |
| `playwrightServerPssKb` | {'int': 3419} |
| `playwrightWorkerPssKb` | {'int': 3419} |
| `sandHostPssKb` | {'int': 3419} |
| `sessionSyncPssKb` | {'int': 3419} |
| `storeFusePssKb` | {'int': 3419} |
| `supervisorPssKb` | {'int': 3419} |
| `systemdJournaldPssKb` | {'int': 3419} |
| `systemdOtherPssKb` | {'int': 3419} |
| `trustAnchorsPssKb` | {'int': 3419} |
| `uaGovernorPssKb` | {'int': 3419} |
| `unrecognizedNodeProcesses` | {'int': 3419} |
| `unrecognizedNodePssKb` | {'int': 3419} |
| `unrecognizedOtherPssKb` | {'int': 3419} |
| `webBotAuthPssKb` | {'int': 3419} |
| `websockifyPssKb` | {'int': 3419} |
| `windowRouterPssKb` | {'int': 3419} |
| `x11vncPssKb` | {'int': 3419} |
| `xfcePanelPssKb` | {'int': 3419} |
| `xfwm4PssKb` | {'int': 3419} |
| `xvfbPssKb` | {'int': 3419} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 710} |
| `kind` | {'str': 710} |
| `source` | {'str': 710} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3419 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
