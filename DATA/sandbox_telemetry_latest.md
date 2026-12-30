# sandbox_telemetry_parse — 2026-12-30 07:11:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2747878 lines=3898
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1774 |
| `process_role_sample` | 1774 |
| `store_fuse_start` | 342 |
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
| `chromeBrowserPssKb` | {'int': 1774} |
| `chromeGpuPssKb` | {'int': 1774} |
| `chromeOtherPssKb` | {'int': 1774} |
| `chromeProcesses` | {'int': 1774} |
| `chromeProfiles` | {'int': 1774} |
| `chromeRendererMaxPssKb` | {'int': 1774} |
| `chromeRendererPssKb` | {'int': 1774} |
| `chromeRenderers` | {'int': 1774} |
| `chromeTabs` | {'int': 1774} |
| `chromeTabsProbedProfiles` | {'int': 1774} |
| `chromeUtilityPssKb` | {'int': 1774} |
| `desktopPssKb` | {'int': 1774} |
| `hostPssKb` | {'int': 1774} |
| `initMode` | {'str': 1774} |
| `kind` | {'str': 1774} |
| `memAvailableKb` | {'int': 1774} |
| `memTotalKb` | {'int': 1774} |
| `memoryTuning` | {'bool': 1774} |
| `otherPssKb` | {'int': 1774} |
| `processes` | {'int': 1774} |
| `pssFallbackProcesses` | {'int': 1774} |
| `pssShmemKb` | {'int': 1774} |
| `shmemKb` | {'int': 1774} |
| `systemdProcesses` | {'int': 1774} |
| `systemdPssKb` | {'int': 1774} |
| `tmpfsDevShmKb` | {'int': 1774} |
| `tmpfsOtherKb` | {'int': 1774} |
| `tmpfsRunKb` | {'int': 1774} |
| `tmpfsRunUserKb` | {'int': 1774} |
| `tmpfsTailnetKb` | {'int': 1774} |
| `tmpfsTotalUsedKb` | {'int': 1774} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1774} |
| `boundedLogPssKb` | {'int': 1774} |
| `boxNodeOtherPssKb` | {'int': 1774} |
| `boxSystemPssKb` | {'int': 1774} |
| `cookiePersistPssKb` | {'int': 1774} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1774} |
| `desktopOtherPssKb` | {'int': 1774} |
| `egressTunnelPssKb` | {'int': 1774} |
| `execDaemonPrimaryPssKb` | {'int': 1774} |
| `execDaemonWindowProcesses` | {'int': 1774} |
| `execDaemonWindowPssKb` | {'int': 1774} |
| `exitWatchPssKb` | {'int': 1774} |
| `kind` | {'str': 1774} |
| `memoryTuning` | {'bool': 1774} |
| `memoryWatchPssKb` | {'int': 1774} |
| `picomPssKb` | {'int': 1774} |
| `playwrightServerPssKb` | {'int': 1774} |
| `playwrightWorkerPssKb` | {'int': 1774} |
| `sandHostPssKb` | {'int': 1774} |
| `sessionSyncPssKb` | {'int': 1774} |
| `storeFusePssKb` | {'int': 1774} |
| `supervisorPssKb` | {'int': 1774} |
| `systemdJournaldPssKb` | {'int': 1774} |
| `systemdOtherPssKb` | {'int': 1774} |
| `trustAnchorsPssKb` | {'int': 1774} |
| `uaGovernorPssKb` | {'int': 1774} |
| `unrecognizedNodeProcesses` | {'int': 1774} |
| `unrecognizedNodePssKb` | {'int': 1774} |
| `unrecognizedOtherPssKb` | {'int': 1774} |
| `webBotAuthPssKb` | {'int': 1774} |
| `websockifyPssKb` | {'int': 1774} |
| `windowRouterPssKb` | {'int': 1774} |
| `x11vncPssKb` | {'int': 1774} |
| `xfcePanelPssKb` | {'int': 1774} |
| `xfwm4PssKb` | {'int': 1774} |
| `xvfbPssKb` | {'int': 1774} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 342} |
| `kind` | {'str': 342} |
| `source` | {'str': 342} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1774 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
