# sandbox_telemetry_parse — 2026-12-31 06:38:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4279737 lines=6087
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2762 |
| `process_role_sample` | 2762 |
| `store_fuse_start` | 551 |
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
| `chromeBrowserPssKb` | {'int': 2762} |
| `chromeGpuPssKb` | {'int': 2762} |
| `chromeOtherPssKb` | {'int': 2762} |
| `chromeProcesses` | {'int': 2762} |
| `chromeProfiles` | {'int': 2762} |
| `chromeRendererMaxPssKb` | {'int': 2762} |
| `chromeRendererPssKb` | {'int': 2762} |
| `chromeRenderers` | {'int': 2762} |
| `chromeTabs` | {'int': 2762} |
| `chromeTabsProbedProfiles` | {'int': 2762} |
| `chromeUtilityPssKb` | {'int': 2762} |
| `desktopPssKb` | {'int': 2762} |
| `hostPssKb` | {'int': 2762} |
| `initMode` | {'str': 2762} |
| `kind` | {'str': 2762} |
| `memAvailableKb` | {'int': 2762} |
| `memTotalKb` | {'int': 2762} |
| `memoryTuning` | {'bool': 2762} |
| `otherPssKb` | {'int': 2762} |
| `processes` | {'int': 2762} |
| `pssFallbackProcesses` | {'int': 2762} |
| `pssShmemKb` | {'int': 2762} |
| `shmemKb` | {'int': 2762} |
| `systemdProcesses` | {'int': 2762} |
| `systemdPssKb` | {'int': 2762} |
| `tmpfsDevShmKb` | {'int': 2762} |
| `tmpfsOtherKb` | {'int': 2762} |
| `tmpfsRunKb` | {'int': 2762} |
| `tmpfsRunUserKb` | {'int': 2762} |
| `tmpfsTailnetKb` | {'int': 2762} |
| `tmpfsTotalUsedKb` | {'int': 2762} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2762} |
| `boundedLogPssKb` | {'int': 2762} |
| `boxNodeOtherPssKb` | {'int': 2762} |
| `boxSystemPssKb` | {'int': 2762} |
| `cookiePersistPssKb` | {'int': 2762} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2762} |
| `desktopOtherPssKb` | {'int': 2762} |
| `egressTunnelPssKb` | {'int': 2762} |
| `execDaemonPrimaryPssKb` | {'int': 2762} |
| `execDaemonWindowProcesses` | {'int': 2762} |
| `execDaemonWindowPssKb` | {'int': 2762} |
| `exitWatchPssKb` | {'int': 2762} |
| `kind` | {'str': 2762} |
| `memoryTuning` | {'bool': 2762} |
| `memoryWatchPssKb` | {'int': 2762} |
| `picomPssKb` | {'int': 2762} |
| `playwrightServerPssKb` | {'int': 2762} |
| `playwrightWorkerPssKb` | {'int': 2762} |
| `sandHostPssKb` | {'int': 2762} |
| `sessionSyncPssKb` | {'int': 2762} |
| `storeFusePssKb` | {'int': 2762} |
| `supervisorPssKb` | {'int': 2762} |
| `systemdJournaldPssKb` | {'int': 2762} |
| `systemdOtherPssKb` | {'int': 2762} |
| `trustAnchorsPssKb` | {'int': 2762} |
| `uaGovernorPssKb` | {'int': 2762} |
| `unrecognizedNodeProcesses` | {'int': 2762} |
| `unrecognizedNodePssKb` | {'int': 2762} |
| `unrecognizedOtherPssKb` | {'int': 2762} |
| `webBotAuthPssKb` | {'int': 2762} |
| `websockifyPssKb` | {'int': 2762} |
| `windowRouterPssKb` | {'int': 2762} |
| `x11vncPssKb` | {'int': 2762} |
| `xfcePanelPssKb` | {'int': 2762} |
| `xfwm4PssKb` | {'int': 2762} |
| `xvfbPssKb` | {'int': 2762} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 551} |
| `kind` | {'str': 551} |
| `source` | {'str': 551} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2762 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
