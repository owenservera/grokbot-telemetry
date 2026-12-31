# sandbox_telemetry_parse — 2026-12-31 11:52:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4616118 lines=6567
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2979 |
| `process_role_sample` | 2979 |
| `store_fuse_start` | 597 |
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
| `chromeBrowserPssKb` | {'int': 2979} |
| `chromeGpuPssKb` | {'int': 2979} |
| `chromeOtherPssKb` | {'int': 2979} |
| `chromeProcesses` | {'int': 2979} |
| `chromeProfiles` | {'int': 2979} |
| `chromeRendererMaxPssKb` | {'int': 2979} |
| `chromeRendererPssKb` | {'int': 2979} |
| `chromeRenderers` | {'int': 2979} |
| `chromeTabs` | {'int': 2979} |
| `chromeTabsProbedProfiles` | {'int': 2979} |
| `chromeUtilityPssKb` | {'int': 2979} |
| `desktopPssKb` | {'int': 2979} |
| `hostPssKb` | {'int': 2979} |
| `initMode` | {'str': 2979} |
| `kind` | {'str': 2979} |
| `memAvailableKb` | {'int': 2979} |
| `memTotalKb` | {'int': 2979} |
| `memoryTuning` | {'bool': 2979} |
| `otherPssKb` | {'int': 2979} |
| `processes` | {'int': 2979} |
| `pssFallbackProcesses` | {'int': 2979} |
| `pssShmemKb` | {'int': 2979} |
| `shmemKb` | {'int': 2979} |
| `systemdProcesses` | {'int': 2979} |
| `systemdPssKb` | {'int': 2979} |
| `tmpfsDevShmKb` | {'int': 2979} |
| `tmpfsOtherKb` | {'int': 2979} |
| `tmpfsRunKb` | {'int': 2979} |
| `tmpfsRunUserKb` | {'int': 2979} |
| `tmpfsTailnetKb` | {'int': 2979} |
| `tmpfsTotalUsedKb` | {'int': 2979} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2979} |
| `boundedLogPssKb` | {'int': 2979} |
| `boxNodeOtherPssKb` | {'int': 2979} |
| `boxSystemPssKb` | {'int': 2979} |
| `cookiePersistPssKb` | {'int': 2979} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2979} |
| `desktopOtherPssKb` | {'int': 2979} |
| `egressTunnelPssKb` | {'int': 2979} |
| `execDaemonPrimaryPssKb` | {'int': 2979} |
| `execDaemonWindowProcesses` | {'int': 2979} |
| `execDaemonWindowPssKb` | {'int': 2979} |
| `exitWatchPssKb` | {'int': 2979} |
| `kind` | {'str': 2979} |
| `memoryTuning` | {'bool': 2979} |
| `memoryWatchPssKb` | {'int': 2979} |
| `picomPssKb` | {'int': 2979} |
| `playwrightServerPssKb` | {'int': 2979} |
| `playwrightWorkerPssKb` | {'int': 2979} |
| `sandHostPssKb` | {'int': 2979} |
| `sessionSyncPssKb` | {'int': 2979} |
| `storeFusePssKb` | {'int': 2979} |
| `supervisorPssKb` | {'int': 2979} |
| `systemdJournaldPssKb` | {'int': 2979} |
| `systemdOtherPssKb` | {'int': 2979} |
| `trustAnchorsPssKb` | {'int': 2979} |
| `uaGovernorPssKb` | {'int': 2979} |
| `unrecognizedNodeProcesses` | {'int': 2979} |
| `unrecognizedNodePssKb` | {'int': 2979} |
| `unrecognizedOtherPssKb` | {'int': 2979} |
| `webBotAuthPssKb` | {'int': 2979} |
| `websockifyPssKb` | {'int': 2979} |
| `windowRouterPssKb` | {'int': 2979} |
| `x11vncPssKb` | {'int': 2979} |
| `xfcePanelPssKb` | {'int': 2979} |
| `xfwm4PssKb` | {'int': 2979} |
| `xvfbPssKb` | {'int': 2979} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 597} |
| `kind` | {'str': 597} |
| `source` | {'str': 597} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2979 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
