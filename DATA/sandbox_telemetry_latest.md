# sandbox_telemetry_parse — 2026-12-29 10:27:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1359378 lines=1937
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 877 |
| `process_role_sample` | 877 |
| `store_fuse_start` | 175 |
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
| `chromeBrowserPssKb` | {'int': 877} |
| `chromeGpuPssKb` | {'int': 877} |
| `chromeOtherPssKb` | {'int': 877} |
| `chromeProcesses` | {'int': 877} |
| `chromeProfiles` | {'int': 877} |
| `chromeRendererMaxPssKb` | {'int': 877} |
| `chromeRendererPssKb` | {'int': 877} |
| `chromeRenderers` | {'int': 877} |
| `chromeTabs` | {'int': 877} |
| `chromeTabsProbedProfiles` | {'int': 877} |
| `chromeUtilityPssKb` | {'int': 877} |
| `desktopPssKb` | {'int': 877} |
| `hostPssKb` | {'int': 877} |
| `initMode` | {'str': 877} |
| `kind` | {'str': 877} |
| `memAvailableKb` | {'int': 877} |
| `memTotalKb` | {'int': 877} |
| `memoryTuning` | {'bool': 877} |
| `otherPssKb` | {'int': 877} |
| `processes` | {'int': 877} |
| `pssFallbackProcesses` | {'int': 877} |
| `pssShmemKb` | {'int': 877} |
| `shmemKb` | {'int': 877} |
| `systemdProcesses` | {'int': 877} |
| `systemdPssKb` | {'int': 877} |
| `tmpfsDevShmKb` | {'int': 877} |
| `tmpfsOtherKb` | {'int': 877} |
| `tmpfsRunKb` | {'int': 877} |
| `tmpfsRunUserKb` | {'int': 877} |
| `tmpfsTailnetKb` | {'int': 877} |
| `tmpfsTotalUsedKb` | {'int': 877} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 877} |
| `boundedLogPssKb` | {'int': 877} |
| `boxNodeOtherPssKb` | {'int': 877} |
| `boxSystemPssKb` | {'int': 877} |
| `cookiePersistPssKb` | {'int': 877} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 877} |
| `desktopOtherPssKb` | {'int': 877} |
| `egressTunnelPssKb` | {'int': 877} |
| `execDaemonPrimaryPssKb` | {'int': 877} |
| `execDaemonWindowProcesses` | {'int': 877} |
| `execDaemonWindowPssKb` | {'int': 877} |
| `exitWatchPssKb` | {'int': 877} |
| `kind` | {'str': 877} |
| `memoryTuning` | {'bool': 877} |
| `memoryWatchPssKb` | {'int': 877} |
| `picomPssKb` | {'int': 877} |
| `playwrightServerPssKb` | {'int': 877} |
| `playwrightWorkerPssKb` | {'int': 877} |
| `sandHostPssKb` | {'int': 877} |
| `sessionSyncPssKb` | {'int': 877} |
| `storeFusePssKb` | {'int': 877} |
| `supervisorPssKb` | {'int': 877} |
| `systemdJournaldPssKb` | {'int': 877} |
| `systemdOtherPssKb` | {'int': 877} |
| `trustAnchorsPssKb` | {'int': 877} |
| `uaGovernorPssKb` | {'int': 877} |
| `unrecognizedNodeProcesses` | {'int': 877} |
| `unrecognizedNodePssKb` | {'int': 877} |
| `unrecognizedOtherPssKb` | {'int': 877} |
| `webBotAuthPssKb` | {'int': 877} |
| `websockifyPssKb` | {'int': 877} |
| `windowRouterPssKb` | {'int': 877} |
| `x11vncPssKb` | {'int': 877} |
| `xfcePanelPssKb` | {'int': 877} |
| `xfwm4PssKb` | {'int': 877} |
| `xvfbPssKb` | {'int': 877} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 175} |
| `kind` | {'str': 175} |
| `source` | {'str': 175} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=877 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
