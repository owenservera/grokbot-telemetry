# sandbox_telemetry_parse — 2026-12-30 06:51:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2727709 lines=3869
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1761 |
| `process_role_sample` | 1761 |
| `store_fuse_start` | 339 |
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
| `chromeBrowserPssKb` | {'int': 1761} |
| `chromeGpuPssKb` | {'int': 1761} |
| `chromeOtherPssKb` | {'int': 1761} |
| `chromeProcesses` | {'int': 1761} |
| `chromeProfiles` | {'int': 1761} |
| `chromeRendererMaxPssKb` | {'int': 1761} |
| `chromeRendererPssKb` | {'int': 1761} |
| `chromeRenderers` | {'int': 1761} |
| `chromeTabs` | {'int': 1761} |
| `chromeTabsProbedProfiles` | {'int': 1761} |
| `chromeUtilityPssKb` | {'int': 1761} |
| `desktopPssKb` | {'int': 1761} |
| `hostPssKb` | {'int': 1761} |
| `initMode` | {'str': 1761} |
| `kind` | {'str': 1761} |
| `memAvailableKb` | {'int': 1761} |
| `memTotalKb` | {'int': 1761} |
| `memoryTuning` | {'bool': 1761} |
| `otherPssKb` | {'int': 1761} |
| `processes` | {'int': 1761} |
| `pssFallbackProcesses` | {'int': 1761} |
| `pssShmemKb` | {'int': 1761} |
| `shmemKb` | {'int': 1761} |
| `systemdProcesses` | {'int': 1761} |
| `systemdPssKb` | {'int': 1761} |
| `tmpfsDevShmKb` | {'int': 1761} |
| `tmpfsOtherKb` | {'int': 1761} |
| `tmpfsRunKb` | {'int': 1761} |
| `tmpfsRunUserKb` | {'int': 1761} |
| `tmpfsTailnetKb` | {'int': 1761} |
| `tmpfsTotalUsedKb` | {'int': 1761} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1761} |
| `boundedLogPssKb` | {'int': 1761} |
| `boxNodeOtherPssKb` | {'int': 1761} |
| `boxSystemPssKb` | {'int': 1761} |
| `cookiePersistPssKb` | {'int': 1761} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1761} |
| `desktopOtherPssKb` | {'int': 1761} |
| `egressTunnelPssKb` | {'int': 1761} |
| `execDaemonPrimaryPssKb` | {'int': 1761} |
| `execDaemonWindowProcesses` | {'int': 1761} |
| `execDaemonWindowPssKb` | {'int': 1761} |
| `exitWatchPssKb` | {'int': 1761} |
| `kind` | {'str': 1761} |
| `memoryTuning` | {'bool': 1761} |
| `memoryWatchPssKb` | {'int': 1761} |
| `picomPssKb` | {'int': 1761} |
| `playwrightServerPssKb` | {'int': 1761} |
| `playwrightWorkerPssKb` | {'int': 1761} |
| `sandHostPssKb` | {'int': 1761} |
| `sessionSyncPssKb` | {'int': 1761} |
| `storeFusePssKb` | {'int': 1761} |
| `supervisorPssKb` | {'int': 1761} |
| `systemdJournaldPssKb` | {'int': 1761} |
| `systemdOtherPssKb` | {'int': 1761} |
| `trustAnchorsPssKb` | {'int': 1761} |
| `uaGovernorPssKb` | {'int': 1761} |
| `unrecognizedNodeProcesses` | {'int': 1761} |
| `unrecognizedNodePssKb` | {'int': 1761} |
| `unrecognizedOtherPssKb` | {'int': 1761} |
| `webBotAuthPssKb` | {'int': 1761} |
| `websockifyPssKb` | {'int': 1761} |
| `windowRouterPssKb` | {'int': 1761} |
| `x11vncPssKb` | {'int': 1761} |
| `xfcePanelPssKb` | {'int': 1761} |
| `xfwm4PssKb` | {'int': 1761} |
| `xvfbPssKb` | {'int': 1761} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 339} |
| `kind` | {'str': 339} |
| `source` | {'str': 339} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1761 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
