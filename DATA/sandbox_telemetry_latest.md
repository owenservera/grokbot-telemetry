# sandbox_telemetry_parse — 2026-12-31 13:52:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4740444 lines=6748
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3059 |
| `process_role_sample` | 3059 |
| `store_fuse_start` | 618 |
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
| `chromeBrowserPssKb` | {'int': 3059} |
| `chromeGpuPssKb` | {'int': 3059} |
| `chromeOtherPssKb` | {'int': 3059} |
| `chromeProcesses` | {'int': 3059} |
| `chromeProfiles` | {'int': 3059} |
| `chromeRendererMaxPssKb` | {'int': 3059} |
| `chromeRendererPssKb` | {'int': 3059} |
| `chromeRenderers` | {'int': 3059} |
| `chromeTabs` | {'int': 3059} |
| `chromeTabsProbedProfiles` | {'int': 3059} |
| `chromeUtilityPssKb` | {'int': 3059} |
| `desktopPssKb` | {'int': 3059} |
| `hostPssKb` | {'int': 3059} |
| `initMode` | {'str': 3059} |
| `kind` | {'str': 3059} |
| `memAvailableKb` | {'int': 3059} |
| `memTotalKb` | {'int': 3059} |
| `memoryTuning` | {'bool': 3059} |
| `otherPssKb` | {'int': 3059} |
| `processes` | {'int': 3059} |
| `pssFallbackProcesses` | {'int': 3059} |
| `pssShmemKb` | {'int': 3059} |
| `shmemKb` | {'int': 3059} |
| `systemdProcesses` | {'int': 3059} |
| `systemdPssKb` | {'int': 3059} |
| `tmpfsDevShmKb` | {'int': 3059} |
| `tmpfsOtherKb` | {'int': 3059} |
| `tmpfsRunKb` | {'int': 3059} |
| `tmpfsRunUserKb` | {'int': 3059} |
| `tmpfsTailnetKb` | {'int': 3059} |
| `tmpfsTotalUsedKb` | {'int': 3059} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3059} |
| `boundedLogPssKb` | {'int': 3059} |
| `boxNodeOtherPssKb` | {'int': 3059} |
| `boxSystemPssKb` | {'int': 3059} |
| `cookiePersistPssKb` | {'int': 3059} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3059} |
| `desktopOtherPssKb` | {'int': 3059} |
| `egressTunnelPssKb` | {'int': 3059} |
| `execDaemonPrimaryPssKb` | {'int': 3059} |
| `execDaemonWindowProcesses` | {'int': 3059} |
| `execDaemonWindowPssKb` | {'int': 3059} |
| `exitWatchPssKb` | {'int': 3059} |
| `kind` | {'str': 3059} |
| `memoryTuning` | {'bool': 3059} |
| `memoryWatchPssKb` | {'int': 3059} |
| `picomPssKb` | {'int': 3059} |
| `playwrightServerPssKb` | {'int': 3059} |
| `playwrightWorkerPssKb` | {'int': 3059} |
| `sandHostPssKb` | {'int': 3059} |
| `sessionSyncPssKb` | {'int': 3059} |
| `storeFusePssKb` | {'int': 3059} |
| `supervisorPssKb` | {'int': 3059} |
| `systemdJournaldPssKb` | {'int': 3059} |
| `systemdOtherPssKb` | {'int': 3059} |
| `trustAnchorsPssKb` | {'int': 3059} |
| `uaGovernorPssKb` | {'int': 3059} |
| `unrecognizedNodeProcesses` | {'int': 3059} |
| `unrecognizedNodePssKb` | {'int': 3059} |
| `unrecognizedOtherPssKb` | {'int': 3059} |
| `webBotAuthPssKb` | {'int': 3059} |
| `websockifyPssKb` | {'int': 3059} |
| `windowRouterPssKb` | {'int': 3059} |
| `x11vncPssKb` | {'int': 3059} |
| `xfcePanelPssKb` | {'int': 3059} |
| `xfwm4PssKb` | {'int': 3059} |
| `xvfbPssKb` | {'int': 3059} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 618} |
| `kind` | {'str': 618} |
| `source` | {'str': 618} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3059 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
