# sandbox_telemetry_parse — 2026-12-30 16:33:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3358728 lines=4770
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2168 |
| `process_role_sample` | 2168 |
| `store_fuse_start` | 426 |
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
| `chromeBrowserPssKb` | {'int': 2168} |
| `chromeGpuPssKb` | {'int': 2168} |
| `chromeOtherPssKb` | {'int': 2168} |
| `chromeProcesses` | {'int': 2168} |
| `chromeProfiles` | {'int': 2168} |
| `chromeRendererMaxPssKb` | {'int': 2168} |
| `chromeRendererPssKb` | {'int': 2168} |
| `chromeRenderers` | {'int': 2168} |
| `chromeTabs` | {'int': 2168} |
| `chromeTabsProbedProfiles` | {'int': 2168} |
| `chromeUtilityPssKb` | {'int': 2168} |
| `desktopPssKb` | {'int': 2168} |
| `hostPssKb` | {'int': 2168} |
| `initMode` | {'str': 2168} |
| `kind` | {'str': 2168} |
| `memAvailableKb` | {'int': 2168} |
| `memTotalKb` | {'int': 2168} |
| `memoryTuning` | {'bool': 2168} |
| `otherPssKb` | {'int': 2168} |
| `processes` | {'int': 2168} |
| `pssFallbackProcesses` | {'int': 2168} |
| `pssShmemKb` | {'int': 2168} |
| `shmemKb` | {'int': 2168} |
| `systemdProcesses` | {'int': 2168} |
| `systemdPssKb` | {'int': 2168} |
| `tmpfsDevShmKb` | {'int': 2168} |
| `tmpfsOtherKb` | {'int': 2168} |
| `tmpfsRunKb` | {'int': 2168} |
| `tmpfsRunUserKb` | {'int': 2168} |
| `tmpfsTailnetKb` | {'int': 2168} |
| `tmpfsTotalUsedKb` | {'int': 2168} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2168} |
| `boundedLogPssKb` | {'int': 2168} |
| `boxNodeOtherPssKb` | {'int': 2168} |
| `boxSystemPssKb` | {'int': 2168} |
| `cookiePersistPssKb` | {'int': 2168} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2168} |
| `desktopOtherPssKb` | {'int': 2168} |
| `egressTunnelPssKb` | {'int': 2168} |
| `execDaemonPrimaryPssKb` | {'int': 2168} |
| `execDaemonWindowProcesses` | {'int': 2168} |
| `execDaemonWindowPssKb` | {'int': 2168} |
| `exitWatchPssKb` | {'int': 2168} |
| `kind` | {'str': 2168} |
| `memoryTuning` | {'bool': 2168} |
| `memoryWatchPssKb` | {'int': 2168} |
| `picomPssKb` | {'int': 2168} |
| `playwrightServerPssKb` | {'int': 2168} |
| `playwrightWorkerPssKb` | {'int': 2168} |
| `sandHostPssKb` | {'int': 2168} |
| `sessionSyncPssKb` | {'int': 2168} |
| `storeFusePssKb` | {'int': 2168} |
| `supervisorPssKb` | {'int': 2168} |
| `systemdJournaldPssKb` | {'int': 2168} |
| `systemdOtherPssKb` | {'int': 2168} |
| `trustAnchorsPssKb` | {'int': 2168} |
| `uaGovernorPssKb` | {'int': 2168} |
| `unrecognizedNodeProcesses` | {'int': 2168} |
| `unrecognizedNodePssKb` | {'int': 2168} |
| `unrecognizedOtherPssKb` | {'int': 2168} |
| `webBotAuthPssKb` | {'int': 2168} |
| `websockifyPssKb` | {'int': 2168} |
| `windowRouterPssKb` | {'int': 2168} |
| `x11vncPssKb` | {'int': 2168} |
| `xfcePanelPssKb` | {'int': 2168} |
| `xfwm4PssKb` | {'int': 2168} |
| `xvfbPssKb` | {'int': 2168} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 426} |
| `kind` | {'str': 426} |
| `source` | {'str': 426} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2168 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
