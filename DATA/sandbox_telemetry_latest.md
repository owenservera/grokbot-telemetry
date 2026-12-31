# sandbox_telemetry_parse — 2026-12-31 17:14:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4959332 lines=7065
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3200 |
| `process_role_sample` | 3200 |
| `store_fuse_start` | 653 |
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
| `chromeBrowserPssKb` | {'int': 3200} |
| `chromeGpuPssKb` | {'int': 3200} |
| `chromeOtherPssKb` | {'int': 3200} |
| `chromeProcesses` | {'int': 3200} |
| `chromeProfiles` | {'int': 3200} |
| `chromeRendererMaxPssKb` | {'int': 3200} |
| `chromeRendererPssKb` | {'int': 3200} |
| `chromeRenderers` | {'int': 3200} |
| `chromeTabs` | {'int': 3200} |
| `chromeTabsProbedProfiles` | {'int': 3200} |
| `chromeUtilityPssKb` | {'int': 3200} |
| `desktopPssKb` | {'int': 3200} |
| `hostPssKb` | {'int': 3200} |
| `initMode` | {'str': 3200} |
| `kind` | {'str': 3200} |
| `memAvailableKb` | {'int': 3200} |
| `memTotalKb` | {'int': 3200} |
| `memoryTuning` | {'bool': 3200} |
| `otherPssKb` | {'int': 3200} |
| `processes` | {'int': 3200} |
| `pssFallbackProcesses` | {'int': 3200} |
| `pssShmemKb` | {'int': 3200} |
| `shmemKb` | {'int': 3200} |
| `systemdProcesses` | {'int': 3200} |
| `systemdPssKb` | {'int': 3200} |
| `tmpfsDevShmKb` | {'int': 3200} |
| `tmpfsOtherKb` | {'int': 3200} |
| `tmpfsRunKb` | {'int': 3200} |
| `tmpfsRunUserKb` | {'int': 3200} |
| `tmpfsTailnetKb` | {'int': 3200} |
| `tmpfsTotalUsedKb` | {'int': 3200} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3200} |
| `boundedLogPssKb` | {'int': 3200} |
| `boxNodeOtherPssKb` | {'int': 3200} |
| `boxSystemPssKb` | {'int': 3200} |
| `cookiePersistPssKb` | {'int': 3200} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3200} |
| `desktopOtherPssKb` | {'int': 3200} |
| `egressTunnelPssKb` | {'int': 3200} |
| `execDaemonPrimaryPssKb` | {'int': 3200} |
| `execDaemonWindowProcesses` | {'int': 3200} |
| `execDaemonWindowPssKb` | {'int': 3200} |
| `exitWatchPssKb` | {'int': 3200} |
| `kind` | {'str': 3200} |
| `memoryTuning` | {'bool': 3200} |
| `memoryWatchPssKb` | {'int': 3200} |
| `picomPssKb` | {'int': 3200} |
| `playwrightServerPssKb` | {'int': 3200} |
| `playwrightWorkerPssKb` | {'int': 3200} |
| `sandHostPssKb` | {'int': 3200} |
| `sessionSyncPssKb` | {'int': 3200} |
| `storeFusePssKb` | {'int': 3200} |
| `supervisorPssKb` | {'int': 3200} |
| `systemdJournaldPssKb` | {'int': 3200} |
| `systemdOtherPssKb` | {'int': 3200} |
| `trustAnchorsPssKb` | {'int': 3200} |
| `uaGovernorPssKb` | {'int': 3200} |
| `unrecognizedNodeProcesses` | {'int': 3200} |
| `unrecognizedNodePssKb` | {'int': 3200} |
| `unrecognizedOtherPssKb` | {'int': 3200} |
| `webBotAuthPssKb` | {'int': 3200} |
| `websockifyPssKb` | {'int': 3200} |
| `windowRouterPssKb` | {'int': 3200} |
| `x11vncPssKb` | {'int': 3200} |
| `xfcePanelPssKb` | {'int': 3200} |
| `xfwm4PssKb` | {'int': 3200} |
| `xvfbPssKb` | {'int': 3200} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 653} |
| `kind` | {'str': 653} |
| `source` | {'str': 653} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3200 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
