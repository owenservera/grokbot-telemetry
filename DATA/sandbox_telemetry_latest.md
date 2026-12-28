# sandbox_telemetry_parse — 2026-12-28 17:16:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=198876 lines=288
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 128 |
| `process_role_sample` | 128 |
| `store_fuse_start` | 24 |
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
| `chromeBrowserPssKb` | {'int': 128} |
| `chromeGpuPssKb` | {'int': 128} |
| `chromeOtherPssKb` | {'int': 128} |
| `chromeProcesses` | {'int': 128} |
| `chromeProfiles` | {'int': 128} |
| `chromeRendererMaxPssKb` | {'int': 128} |
| `chromeRendererPssKb` | {'int': 128} |
| `chromeRenderers` | {'int': 128} |
| `chromeTabs` | {'int': 128} |
| `chromeTabsProbedProfiles` | {'int': 128} |
| `chromeUtilityPssKb` | {'int': 128} |
| `desktopPssKb` | {'int': 128} |
| `hostPssKb` | {'int': 128} |
| `initMode` | {'str': 128} |
| `kind` | {'str': 128} |
| `memAvailableKb` | {'int': 128} |
| `memTotalKb` | {'int': 128} |
| `memoryTuning` | {'bool': 128} |
| `otherPssKb` | {'int': 128} |
| `processes` | {'int': 128} |
| `pssFallbackProcesses` | {'int': 128} |
| `pssShmemKb` | {'int': 128} |
| `shmemKb` | {'int': 128} |
| `systemdProcesses` | {'int': 128} |
| `systemdPssKb` | {'int': 128} |
| `tmpfsDevShmKb` | {'int': 128} |
| `tmpfsOtherKb` | {'int': 128} |
| `tmpfsRunKb` | {'int': 128} |
| `tmpfsRunUserKb` | {'int': 128} |
| `tmpfsTailnetKb` | {'int': 128} |
| `tmpfsTotalUsedKb` | {'int': 128} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 128} |
| `boundedLogPssKb` | {'int': 128} |
| `boxNodeOtherPssKb` | {'int': 128} |
| `boxSystemPssKb` | {'int': 128} |
| `cookiePersistPssKb` | {'int': 128} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 128} |
| `desktopOtherPssKb` | {'int': 128} |
| `egressTunnelPssKb` | {'int': 128} |
| `execDaemonPrimaryPssKb` | {'int': 128} |
| `execDaemonWindowProcesses` | {'int': 128} |
| `execDaemonWindowPssKb` | {'int': 128} |
| `exitWatchPssKb` | {'int': 128} |
| `kind` | {'str': 128} |
| `memoryTuning` | {'bool': 128} |
| `memoryWatchPssKb` | {'int': 128} |
| `picomPssKb` | {'int': 128} |
| `playwrightServerPssKb` | {'int': 128} |
| `playwrightWorkerPssKb` | {'int': 128} |
| `sandHostPssKb` | {'int': 128} |
| `sessionSyncPssKb` | {'int': 128} |
| `storeFusePssKb` | {'int': 128} |
| `supervisorPssKb` | {'int': 128} |
| `systemdJournaldPssKb` | {'int': 128} |
| `systemdOtherPssKb` | {'int': 128} |
| `trustAnchorsPssKb` | {'int': 128} |
| `uaGovernorPssKb` | {'int': 128} |
| `unrecognizedNodeProcesses` | {'int': 128} |
| `unrecognizedNodePssKb` | {'int': 128} |
| `unrecognizedOtherPssKb` | {'int': 128} |
| `webBotAuthPssKb` | {'int': 128} |
| `websockifyPssKb` | {'int': 128} |
| `windowRouterPssKb` | {'int': 128} |
| `x11vncPssKb` | {'int': 128} |
| `xfcePanelPssKb` | {'int': 128} |
| `xfwm4PssKb` | {'int': 128} |
| `xvfbPssKb` | {'int': 128} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 24} |
| `kind` | {'str': 24} |
| `source` | {'str': 24} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=128 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
