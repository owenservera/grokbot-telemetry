# sandbox_telemetry_parse — 2026-12-29 07:53:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1189152 lines=1697
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 767 |
| `process_role_sample` | 767 |
| `store_fuse_start` | 155 |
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
| `chromeBrowserPssKb` | {'int': 767} |
| `chromeGpuPssKb` | {'int': 767} |
| `chromeOtherPssKb` | {'int': 767} |
| `chromeProcesses` | {'int': 767} |
| `chromeProfiles` | {'int': 767} |
| `chromeRendererMaxPssKb` | {'int': 767} |
| `chromeRendererPssKb` | {'int': 767} |
| `chromeRenderers` | {'int': 767} |
| `chromeTabs` | {'int': 767} |
| `chromeTabsProbedProfiles` | {'int': 767} |
| `chromeUtilityPssKb` | {'int': 767} |
| `desktopPssKb` | {'int': 767} |
| `hostPssKb` | {'int': 767} |
| `initMode` | {'str': 767} |
| `kind` | {'str': 767} |
| `memAvailableKb` | {'int': 767} |
| `memTotalKb` | {'int': 767} |
| `memoryTuning` | {'bool': 767} |
| `otherPssKb` | {'int': 767} |
| `processes` | {'int': 767} |
| `pssFallbackProcesses` | {'int': 767} |
| `pssShmemKb` | {'int': 767} |
| `shmemKb` | {'int': 767} |
| `systemdProcesses` | {'int': 767} |
| `systemdPssKb` | {'int': 767} |
| `tmpfsDevShmKb` | {'int': 767} |
| `tmpfsOtherKb` | {'int': 767} |
| `tmpfsRunKb` | {'int': 767} |
| `tmpfsRunUserKb` | {'int': 767} |
| `tmpfsTailnetKb` | {'int': 767} |
| `tmpfsTotalUsedKb` | {'int': 767} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 767} |
| `boundedLogPssKb` | {'int': 767} |
| `boxNodeOtherPssKb` | {'int': 767} |
| `boxSystemPssKb` | {'int': 767} |
| `cookiePersistPssKb` | {'int': 767} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 767} |
| `desktopOtherPssKb` | {'int': 767} |
| `egressTunnelPssKb` | {'int': 767} |
| `execDaemonPrimaryPssKb` | {'int': 767} |
| `execDaemonWindowProcesses` | {'int': 767} |
| `execDaemonWindowPssKb` | {'int': 767} |
| `exitWatchPssKb` | {'int': 767} |
| `kind` | {'str': 767} |
| `memoryTuning` | {'bool': 767} |
| `memoryWatchPssKb` | {'int': 767} |
| `picomPssKb` | {'int': 767} |
| `playwrightServerPssKb` | {'int': 767} |
| `playwrightWorkerPssKb` | {'int': 767} |
| `sandHostPssKb` | {'int': 767} |
| `sessionSyncPssKb` | {'int': 767} |
| `storeFusePssKb` | {'int': 767} |
| `supervisorPssKb` | {'int': 767} |
| `systemdJournaldPssKb` | {'int': 767} |
| `systemdOtherPssKb` | {'int': 767} |
| `trustAnchorsPssKb` | {'int': 767} |
| `uaGovernorPssKb` | {'int': 767} |
| `unrecognizedNodeProcesses` | {'int': 767} |
| `unrecognizedNodePssKb` | {'int': 767} |
| `unrecognizedOtherPssKb` | {'int': 767} |
| `webBotAuthPssKb` | {'int': 767} |
| `websockifyPssKb` | {'int': 767} |
| `windowRouterPssKb` | {'int': 767} |
| `x11vncPssKb` | {'int': 767} |
| `xfcePanelPssKb` | {'int': 767} |
| `xfwm4PssKb` | {'int': 767} |
| `xvfbPssKb` | {'int': 767} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 155} |
| `kind` | {'str': 155} |
| `source` | {'str': 155} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=767 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
