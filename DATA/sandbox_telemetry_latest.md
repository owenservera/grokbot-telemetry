# sandbox_telemetry_parse — 2026-12-29 04:30:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=964611 lines=1379
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 622 |
| `process_role_sample` | 622 |
| `store_fuse_start` | 127 |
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
| `chromeBrowserPssKb` | {'int': 622} |
| `chromeGpuPssKb` | {'int': 622} |
| `chromeOtherPssKb` | {'int': 622} |
| `chromeProcesses` | {'int': 622} |
| `chromeProfiles` | {'int': 622} |
| `chromeRendererMaxPssKb` | {'int': 622} |
| `chromeRendererPssKb` | {'int': 622} |
| `chromeRenderers` | {'int': 622} |
| `chromeTabs` | {'int': 622} |
| `chromeTabsProbedProfiles` | {'int': 622} |
| `chromeUtilityPssKb` | {'int': 622} |
| `desktopPssKb` | {'int': 622} |
| `hostPssKb` | {'int': 622} |
| `initMode` | {'str': 622} |
| `kind` | {'str': 622} |
| `memAvailableKb` | {'int': 622} |
| `memTotalKb` | {'int': 622} |
| `memoryTuning` | {'bool': 622} |
| `otherPssKb` | {'int': 622} |
| `processes` | {'int': 622} |
| `pssFallbackProcesses` | {'int': 622} |
| `pssShmemKb` | {'int': 622} |
| `shmemKb` | {'int': 622} |
| `systemdProcesses` | {'int': 622} |
| `systemdPssKb` | {'int': 622} |
| `tmpfsDevShmKb` | {'int': 622} |
| `tmpfsOtherKb` | {'int': 622} |
| `tmpfsRunKb` | {'int': 622} |
| `tmpfsRunUserKb` | {'int': 622} |
| `tmpfsTailnetKb` | {'int': 622} |
| `tmpfsTotalUsedKb` | {'int': 622} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 622} |
| `boundedLogPssKb` | {'int': 622} |
| `boxNodeOtherPssKb` | {'int': 622} |
| `boxSystemPssKb` | {'int': 622} |
| `cookiePersistPssKb` | {'int': 622} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 622} |
| `desktopOtherPssKb` | {'int': 622} |
| `egressTunnelPssKb` | {'int': 622} |
| `execDaemonPrimaryPssKb` | {'int': 622} |
| `execDaemonWindowProcesses` | {'int': 622} |
| `execDaemonWindowPssKb` | {'int': 622} |
| `exitWatchPssKb` | {'int': 622} |
| `kind` | {'str': 622} |
| `memoryTuning` | {'bool': 622} |
| `memoryWatchPssKb` | {'int': 622} |
| `picomPssKb` | {'int': 622} |
| `playwrightServerPssKb` | {'int': 622} |
| `playwrightWorkerPssKb` | {'int': 622} |
| `sandHostPssKb` | {'int': 622} |
| `sessionSyncPssKb` | {'int': 622} |
| `storeFusePssKb` | {'int': 622} |
| `supervisorPssKb` | {'int': 622} |
| `systemdJournaldPssKb` | {'int': 622} |
| `systemdOtherPssKb` | {'int': 622} |
| `trustAnchorsPssKb` | {'int': 622} |
| `uaGovernorPssKb` | {'int': 622} |
| `unrecognizedNodeProcesses` | {'int': 622} |
| `unrecognizedNodePssKb` | {'int': 622} |
| `unrecognizedOtherPssKb` | {'int': 622} |
| `webBotAuthPssKb` | {'int': 622} |
| `websockifyPssKb` | {'int': 622} |
| `windowRouterPssKb` | {'int': 622} |
| `x11vncPssKb` | {'int': 622} |
| `xfcePanelPssKb` | {'int': 622} |
| `xfwm4PssKb` | {'int': 622} |
| `xvfbPssKb` | {'int': 622} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 127} |
| `kind` | {'str': 127} |
| `source` | {'str': 127} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=622 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
