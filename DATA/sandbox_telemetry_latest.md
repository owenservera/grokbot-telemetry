# sandbox_telemetry_parse — 2026-12-31 07:41:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4338835 lines=6174
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2800 |
| `process_role_sample` | 2800 |
| `store_fuse_start` | 562 |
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
| `chromeBrowserPssKb` | {'int': 2800} |
| `chromeGpuPssKb` | {'int': 2800} |
| `chromeOtherPssKb` | {'int': 2800} |
| `chromeProcesses` | {'int': 2800} |
| `chromeProfiles` | {'int': 2800} |
| `chromeRendererMaxPssKb` | {'int': 2800} |
| `chromeRendererPssKb` | {'int': 2800} |
| `chromeRenderers` | {'int': 2800} |
| `chromeTabs` | {'int': 2800} |
| `chromeTabsProbedProfiles` | {'int': 2800} |
| `chromeUtilityPssKb` | {'int': 2800} |
| `desktopPssKb` | {'int': 2800} |
| `hostPssKb` | {'int': 2800} |
| `initMode` | {'str': 2800} |
| `kind` | {'str': 2800} |
| `memAvailableKb` | {'int': 2800} |
| `memTotalKb` | {'int': 2800} |
| `memoryTuning` | {'bool': 2800} |
| `otherPssKb` | {'int': 2800} |
| `processes` | {'int': 2800} |
| `pssFallbackProcesses` | {'int': 2800} |
| `pssShmemKb` | {'int': 2800} |
| `shmemKb` | {'int': 2800} |
| `systemdProcesses` | {'int': 2800} |
| `systemdPssKb` | {'int': 2800} |
| `tmpfsDevShmKb` | {'int': 2800} |
| `tmpfsOtherKb` | {'int': 2800} |
| `tmpfsRunKb` | {'int': 2800} |
| `tmpfsRunUserKb` | {'int': 2800} |
| `tmpfsTailnetKb` | {'int': 2800} |
| `tmpfsTotalUsedKb` | {'int': 2800} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2800} |
| `boundedLogPssKb` | {'int': 2800} |
| `boxNodeOtherPssKb` | {'int': 2800} |
| `boxSystemPssKb` | {'int': 2800} |
| `cookiePersistPssKb` | {'int': 2800} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2800} |
| `desktopOtherPssKb` | {'int': 2800} |
| `egressTunnelPssKb` | {'int': 2800} |
| `execDaemonPrimaryPssKb` | {'int': 2800} |
| `execDaemonWindowProcesses` | {'int': 2800} |
| `execDaemonWindowPssKb` | {'int': 2800} |
| `exitWatchPssKb` | {'int': 2800} |
| `kind` | {'str': 2800} |
| `memoryTuning` | {'bool': 2800} |
| `memoryWatchPssKb` | {'int': 2800} |
| `picomPssKb` | {'int': 2800} |
| `playwrightServerPssKb` | {'int': 2800} |
| `playwrightWorkerPssKb` | {'int': 2800} |
| `sandHostPssKb` | {'int': 2800} |
| `sessionSyncPssKb` | {'int': 2800} |
| `storeFusePssKb` | {'int': 2800} |
| `supervisorPssKb` | {'int': 2800} |
| `systemdJournaldPssKb` | {'int': 2800} |
| `systemdOtherPssKb` | {'int': 2800} |
| `trustAnchorsPssKb` | {'int': 2800} |
| `uaGovernorPssKb` | {'int': 2800} |
| `unrecognizedNodeProcesses` | {'int': 2800} |
| `unrecognizedNodePssKb` | {'int': 2800} |
| `unrecognizedOtherPssKb` | {'int': 2800} |
| `webBotAuthPssKb` | {'int': 2800} |
| `websockifyPssKb` | {'int': 2800} |
| `windowRouterPssKb` | {'int': 2800} |
| `x11vncPssKb` | {'int': 2800} |
| `xfcePanelPssKb` | {'int': 2800} |
| `xfwm4PssKb` | {'int': 2800} |
| `xvfbPssKb` | {'int': 2800} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 562} |
| `kind` | {'str': 562} |
| `source` | {'str': 562} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2800 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
