# sandbox_telemetry_parse — 2026-12-29 03:35:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=898283 lines=1288
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 579 |
| `process_role_sample` | 579 |
| `store_fuse_start` | 122 |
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
| `chromeBrowserPssKb` | {'int': 579} |
| `chromeGpuPssKb` | {'int': 579} |
| `chromeOtherPssKb` | {'int': 579} |
| `chromeProcesses` | {'int': 579} |
| `chromeProfiles` | {'int': 579} |
| `chromeRendererMaxPssKb` | {'int': 579} |
| `chromeRendererPssKb` | {'int': 579} |
| `chromeRenderers` | {'int': 579} |
| `chromeTabs` | {'int': 579} |
| `chromeTabsProbedProfiles` | {'int': 579} |
| `chromeUtilityPssKb` | {'int': 579} |
| `desktopPssKb` | {'int': 579} |
| `hostPssKb` | {'int': 579} |
| `initMode` | {'str': 579} |
| `kind` | {'str': 579} |
| `memAvailableKb` | {'int': 579} |
| `memTotalKb` | {'int': 579} |
| `memoryTuning` | {'bool': 579} |
| `otherPssKb` | {'int': 579} |
| `processes` | {'int': 579} |
| `pssFallbackProcesses` | {'int': 579} |
| `pssShmemKb` | {'int': 579} |
| `shmemKb` | {'int': 579} |
| `systemdProcesses` | {'int': 579} |
| `systemdPssKb` | {'int': 579} |
| `tmpfsDevShmKb` | {'int': 579} |
| `tmpfsOtherKb` | {'int': 579} |
| `tmpfsRunKb` | {'int': 579} |
| `tmpfsRunUserKb` | {'int': 579} |
| `tmpfsTailnetKb` | {'int': 579} |
| `tmpfsTotalUsedKb` | {'int': 579} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 579} |
| `boundedLogPssKb` | {'int': 579} |
| `boxNodeOtherPssKb` | {'int': 579} |
| `boxSystemPssKb` | {'int': 579} |
| `cookiePersistPssKb` | {'int': 579} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 579} |
| `desktopOtherPssKb` | {'int': 579} |
| `egressTunnelPssKb` | {'int': 579} |
| `execDaemonPrimaryPssKb` | {'int': 579} |
| `execDaemonWindowProcesses` | {'int': 579} |
| `execDaemonWindowPssKb` | {'int': 579} |
| `exitWatchPssKb` | {'int': 579} |
| `kind` | {'str': 579} |
| `memoryTuning` | {'bool': 579} |
| `memoryWatchPssKb` | {'int': 579} |
| `picomPssKb` | {'int': 579} |
| `playwrightServerPssKb` | {'int': 579} |
| `playwrightWorkerPssKb` | {'int': 579} |
| `sandHostPssKb` | {'int': 579} |
| `sessionSyncPssKb` | {'int': 579} |
| `storeFusePssKb` | {'int': 579} |
| `supervisorPssKb` | {'int': 579} |
| `systemdJournaldPssKb` | {'int': 579} |
| `systemdOtherPssKb` | {'int': 579} |
| `trustAnchorsPssKb` | {'int': 579} |
| `uaGovernorPssKb` | {'int': 579} |
| `unrecognizedNodeProcesses` | {'int': 579} |
| `unrecognizedNodePssKb` | {'int': 579} |
| `unrecognizedOtherPssKb` | {'int': 579} |
| `webBotAuthPssKb` | {'int': 579} |
| `websockifyPssKb` | {'int': 579} |
| `windowRouterPssKb` | {'int': 579} |
| `x11vncPssKb` | {'int': 579} |
| `xfcePanelPssKb` | {'int': 579} |
| `xfwm4PssKb` | {'int': 579} |
| `xvfbPssKb` | {'int': 579} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 122} |
| `kind` | {'str': 122} |
| `source` | {'str': 122} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=579 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
