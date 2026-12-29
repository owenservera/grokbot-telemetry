# sandbox_telemetry_parse — 2026-12-29 12:18:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1477123 lines=2105
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 953 |
| `process_role_sample` | 953 |
| `store_fuse_start` | 191 |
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
| `chromeBrowserPssKb` | {'int': 953} |
| `chromeGpuPssKb` | {'int': 953} |
| `chromeOtherPssKb` | {'int': 953} |
| `chromeProcesses` | {'int': 953} |
| `chromeProfiles` | {'int': 953} |
| `chromeRendererMaxPssKb` | {'int': 953} |
| `chromeRendererPssKb` | {'int': 953} |
| `chromeRenderers` | {'int': 953} |
| `chromeTabs` | {'int': 953} |
| `chromeTabsProbedProfiles` | {'int': 953} |
| `chromeUtilityPssKb` | {'int': 953} |
| `desktopPssKb` | {'int': 953} |
| `hostPssKb` | {'int': 953} |
| `initMode` | {'str': 953} |
| `kind` | {'str': 953} |
| `memAvailableKb` | {'int': 953} |
| `memTotalKb` | {'int': 953} |
| `memoryTuning` | {'bool': 953} |
| `otherPssKb` | {'int': 953} |
| `processes` | {'int': 953} |
| `pssFallbackProcesses` | {'int': 953} |
| `pssShmemKb` | {'int': 953} |
| `shmemKb` | {'int': 953} |
| `systemdProcesses` | {'int': 953} |
| `systemdPssKb` | {'int': 953} |
| `tmpfsDevShmKb` | {'int': 953} |
| `tmpfsOtherKb` | {'int': 953} |
| `tmpfsRunKb` | {'int': 953} |
| `tmpfsRunUserKb` | {'int': 953} |
| `tmpfsTailnetKb` | {'int': 953} |
| `tmpfsTotalUsedKb` | {'int': 953} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 953} |
| `boundedLogPssKb` | {'int': 953} |
| `boxNodeOtherPssKb` | {'int': 953} |
| `boxSystemPssKb` | {'int': 953} |
| `cookiePersistPssKb` | {'int': 953} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 953} |
| `desktopOtherPssKb` | {'int': 953} |
| `egressTunnelPssKb` | {'int': 953} |
| `execDaemonPrimaryPssKb` | {'int': 953} |
| `execDaemonWindowProcesses` | {'int': 953} |
| `execDaemonWindowPssKb` | {'int': 953} |
| `exitWatchPssKb` | {'int': 953} |
| `kind` | {'str': 953} |
| `memoryTuning` | {'bool': 953} |
| `memoryWatchPssKb` | {'int': 953} |
| `picomPssKb` | {'int': 953} |
| `playwrightServerPssKb` | {'int': 953} |
| `playwrightWorkerPssKb` | {'int': 953} |
| `sandHostPssKb` | {'int': 953} |
| `sessionSyncPssKb` | {'int': 953} |
| `storeFusePssKb` | {'int': 953} |
| `supervisorPssKb` | {'int': 953} |
| `systemdJournaldPssKb` | {'int': 953} |
| `systemdOtherPssKb` | {'int': 953} |
| `trustAnchorsPssKb` | {'int': 953} |
| `uaGovernorPssKb` | {'int': 953} |
| `unrecognizedNodeProcesses` | {'int': 953} |
| `unrecognizedNodePssKb` | {'int': 953} |
| `unrecognizedOtherPssKb` | {'int': 953} |
| `webBotAuthPssKb` | {'int': 953} |
| `websockifyPssKb` | {'int': 953} |
| `windowRouterPssKb` | {'int': 953} |
| `x11vncPssKb` | {'int': 953} |
| `xfcePanelPssKb` | {'int': 953} |
| `xfwm4PssKb` | {'int': 953} |
| `xvfbPssKb` | {'int': 953} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 191} |
| `kind` | {'str': 191} |
| `source` | {'str': 191} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=953 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
