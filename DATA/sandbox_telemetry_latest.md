# sandbox_telemetry_parse — 2026-12-29 07:39:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1178267 lines=1681
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 760 |
| `process_role_sample` | 760 |
| `store_fuse_start` | 153 |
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
| `chromeBrowserPssKb` | {'int': 760} |
| `chromeGpuPssKb` | {'int': 760} |
| `chromeOtherPssKb` | {'int': 760} |
| `chromeProcesses` | {'int': 760} |
| `chromeProfiles` | {'int': 760} |
| `chromeRendererMaxPssKb` | {'int': 760} |
| `chromeRendererPssKb` | {'int': 760} |
| `chromeRenderers` | {'int': 760} |
| `chromeTabs` | {'int': 760} |
| `chromeTabsProbedProfiles` | {'int': 760} |
| `chromeUtilityPssKb` | {'int': 760} |
| `desktopPssKb` | {'int': 760} |
| `hostPssKb` | {'int': 760} |
| `initMode` | {'str': 760} |
| `kind` | {'str': 760} |
| `memAvailableKb` | {'int': 760} |
| `memTotalKb` | {'int': 760} |
| `memoryTuning` | {'bool': 760} |
| `otherPssKb` | {'int': 760} |
| `processes` | {'int': 760} |
| `pssFallbackProcesses` | {'int': 760} |
| `pssShmemKb` | {'int': 760} |
| `shmemKb` | {'int': 760} |
| `systemdProcesses` | {'int': 760} |
| `systemdPssKb` | {'int': 760} |
| `tmpfsDevShmKb` | {'int': 760} |
| `tmpfsOtherKb` | {'int': 760} |
| `tmpfsRunKb` | {'int': 760} |
| `tmpfsRunUserKb` | {'int': 760} |
| `tmpfsTailnetKb` | {'int': 760} |
| `tmpfsTotalUsedKb` | {'int': 760} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 760} |
| `boundedLogPssKb` | {'int': 760} |
| `boxNodeOtherPssKb` | {'int': 760} |
| `boxSystemPssKb` | {'int': 760} |
| `cookiePersistPssKb` | {'int': 760} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 760} |
| `desktopOtherPssKb` | {'int': 760} |
| `egressTunnelPssKb` | {'int': 760} |
| `execDaemonPrimaryPssKb` | {'int': 760} |
| `execDaemonWindowProcesses` | {'int': 760} |
| `execDaemonWindowPssKb` | {'int': 760} |
| `exitWatchPssKb` | {'int': 760} |
| `kind` | {'str': 760} |
| `memoryTuning` | {'bool': 760} |
| `memoryWatchPssKb` | {'int': 760} |
| `picomPssKb` | {'int': 760} |
| `playwrightServerPssKb` | {'int': 760} |
| `playwrightWorkerPssKb` | {'int': 760} |
| `sandHostPssKb` | {'int': 760} |
| `sessionSyncPssKb` | {'int': 760} |
| `storeFusePssKb` | {'int': 760} |
| `supervisorPssKb` | {'int': 760} |
| `systemdJournaldPssKb` | {'int': 760} |
| `systemdOtherPssKb` | {'int': 760} |
| `trustAnchorsPssKb` | {'int': 760} |
| `uaGovernorPssKb` | {'int': 760} |
| `unrecognizedNodeProcesses` | {'int': 760} |
| `unrecognizedNodePssKb` | {'int': 760} |
| `unrecognizedOtherPssKb` | {'int': 760} |
| `webBotAuthPssKb` | {'int': 760} |
| `websockifyPssKb` | {'int': 760} |
| `windowRouterPssKb` | {'int': 760} |
| `x11vncPssKb` | {'int': 760} |
| `xfcePanelPssKb` | {'int': 760} |
| `xfwm4PssKb` | {'int': 760} |
| `xvfbPssKb` | {'int': 760} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 153} |
| `kind` | {'str': 153} |
| `source` | {'str': 153} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=760 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
