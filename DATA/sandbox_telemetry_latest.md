# sandbox_telemetry_parse — 2026-12-28 15:44:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=96605 lines=142
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 62 |
| `process_role_sample` | 62 |
| `store_fuse_start` | 10 |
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
| `chromeBrowserPssKb` | {'int': 62} |
| `chromeGpuPssKb` | {'int': 62} |
| `chromeOtherPssKb` | {'int': 62} |
| `chromeProcesses` | {'int': 62} |
| `chromeProfiles` | {'int': 62} |
| `chromeRendererMaxPssKb` | {'int': 62} |
| `chromeRendererPssKb` | {'int': 62} |
| `chromeRenderers` | {'int': 62} |
| `chromeTabs` | {'int': 62} |
| `chromeTabsProbedProfiles` | {'int': 62} |
| `chromeUtilityPssKb` | {'int': 62} |
| `desktopPssKb` | {'int': 62} |
| `hostPssKb` | {'int': 62} |
| `initMode` | {'str': 62} |
| `kind` | {'str': 62} |
| `memAvailableKb` | {'int': 62} |
| `memTotalKb` | {'int': 62} |
| `memoryTuning` | {'bool': 62} |
| `otherPssKb` | {'int': 62} |
| `processes` | {'int': 62} |
| `pssFallbackProcesses` | {'int': 62} |
| `pssShmemKb` | {'int': 62} |
| `shmemKb` | {'int': 62} |
| `systemdProcesses` | {'int': 62} |
| `systemdPssKb` | {'int': 62} |
| `tmpfsDevShmKb` | {'int': 62} |
| `tmpfsOtherKb` | {'int': 62} |
| `tmpfsRunKb` | {'int': 62} |
| `tmpfsRunUserKb` | {'int': 62} |
| `tmpfsTailnetKb` | {'int': 62} |
| `tmpfsTotalUsedKb` | {'int': 62} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 62} |
| `boundedLogPssKb` | {'int': 62} |
| `boxNodeOtherPssKb` | {'int': 62} |
| `boxSystemPssKb` | {'int': 62} |
| `cookiePersistPssKb` | {'int': 62} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 62} |
| `desktopOtherPssKb` | {'int': 62} |
| `egressTunnelPssKb` | {'int': 62} |
| `execDaemonPrimaryPssKb` | {'int': 62} |
| `execDaemonWindowProcesses` | {'int': 62} |
| `execDaemonWindowPssKb` | {'int': 62} |
| `exitWatchPssKb` | {'int': 62} |
| `kind` | {'str': 62} |
| `memoryTuning` | {'bool': 62} |
| `memoryWatchPssKb` | {'int': 62} |
| `picomPssKb` | {'int': 62} |
| `playwrightServerPssKb` | {'int': 62} |
| `playwrightWorkerPssKb` | {'int': 62} |
| `sandHostPssKb` | {'int': 62} |
| `sessionSyncPssKb` | {'int': 62} |
| `storeFusePssKb` | {'int': 62} |
| `supervisorPssKb` | {'int': 62} |
| `systemdJournaldPssKb` | {'int': 62} |
| `systemdOtherPssKb` | {'int': 62} |
| `trustAnchorsPssKb` | {'int': 62} |
| `uaGovernorPssKb` | {'int': 62} |
| `unrecognizedNodeProcesses` | {'int': 62} |
| `unrecognizedNodePssKb` | {'int': 62} |
| `unrecognizedOtherPssKb` | {'int': 62} |
| `webBotAuthPssKb` | {'int': 62} |
| `websockifyPssKb` | {'int': 62} |
| `windowRouterPssKb` | {'int': 62} |
| `x11vncPssKb` | {'int': 62} |
| `xfcePanelPssKb` | {'int': 62} |
| `xfwm4PssKb` | {'int': 62} |
| `xvfbPssKb` | {'int': 62} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 10} |
| `kind` | {'str': 10} |
| `source` | {'str': 10} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=62 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
