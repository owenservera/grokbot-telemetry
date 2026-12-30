# sandbox_telemetry_parse — 2026-12-30 06:15:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2687364 lines=3811
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1735 |
| `process_role_sample` | 1735 |
| `store_fuse_start` | 333 |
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
| `chromeBrowserPssKb` | {'int': 1735} |
| `chromeGpuPssKb` | {'int': 1735} |
| `chromeOtherPssKb` | {'int': 1735} |
| `chromeProcesses` | {'int': 1735} |
| `chromeProfiles` | {'int': 1735} |
| `chromeRendererMaxPssKb` | {'int': 1735} |
| `chromeRendererPssKb` | {'int': 1735} |
| `chromeRenderers` | {'int': 1735} |
| `chromeTabs` | {'int': 1735} |
| `chromeTabsProbedProfiles` | {'int': 1735} |
| `chromeUtilityPssKb` | {'int': 1735} |
| `desktopPssKb` | {'int': 1735} |
| `hostPssKb` | {'int': 1735} |
| `initMode` | {'str': 1735} |
| `kind` | {'str': 1735} |
| `memAvailableKb` | {'int': 1735} |
| `memTotalKb` | {'int': 1735} |
| `memoryTuning` | {'bool': 1735} |
| `otherPssKb` | {'int': 1735} |
| `processes` | {'int': 1735} |
| `pssFallbackProcesses` | {'int': 1735} |
| `pssShmemKb` | {'int': 1735} |
| `shmemKb` | {'int': 1735} |
| `systemdProcesses` | {'int': 1735} |
| `systemdPssKb` | {'int': 1735} |
| `tmpfsDevShmKb` | {'int': 1735} |
| `tmpfsOtherKb` | {'int': 1735} |
| `tmpfsRunKb` | {'int': 1735} |
| `tmpfsRunUserKb` | {'int': 1735} |
| `tmpfsTailnetKb` | {'int': 1735} |
| `tmpfsTotalUsedKb` | {'int': 1735} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1735} |
| `boundedLogPssKb` | {'int': 1735} |
| `boxNodeOtherPssKb` | {'int': 1735} |
| `boxSystemPssKb` | {'int': 1735} |
| `cookiePersistPssKb` | {'int': 1735} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1735} |
| `desktopOtherPssKb` | {'int': 1735} |
| `egressTunnelPssKb` | {'int': 1735} |
| `execDaemonPrimaryPssKb` | {'int': 1735} |
| `execDaemonWindowProcesses` | {'int': 1735} |
| `execDaemonWindowPssKb` | {'int': 1735} |
| `exitWatchPssKb` | {'int': 1735} |
| `kind` | {'str': 1735} |
| `memoryTuning` | {'bool': 1735} |
| `memoryWatchPssKb` | {'int': 1735} |
| `picomPssKb` | {'int': 1735} |
| `playwrightServerPssKb` | {'int': 1735} |
| `playwrightWorkerPssKb` | {'int': 1735} |
| `sandHostPssKb` | {'int': 1735} |
| `sessionSyncPssKb` | {'int': 1735} |
| `storeFusePssKb` | {'int': 1735} |
| `supervisorPssKb` | {'int': 1735} |
| `systemdJournaldPssKb` | {'int': 1735} |
| `systemdOtherPssKb` | {'int': 1735} |
| `trustAnchorsPssKb` | {'int': 1735} |
| `uaGovernorPssKb` | {'int': 1735} |
| `unrecognizedNodeProcesses` | {'int': 1735} |
| `unrecognizedNodePssKb` | {'int': 1735} |
| `unrecognizedOtherPssKb` | {'int': 1735} |
| `webBotAuthPssKb` | {'int': 1735} |
| `websockifyPssKb` | {'int': 1735} |
| `windowRouterPssKb` | {'int': 1735} |
| `x11vncPssKb` | {'int': 1735} |
| `xfcePanelPssKb` | {'int': 1735} |
| `xfwm4PssKb` | {'int': 1735} |
| `xvfbPssKb` | {'int': 1735} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1735 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
