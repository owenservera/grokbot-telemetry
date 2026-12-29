# sandbox_telemetry_parse — 2026-12-29 17:33:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1825480 lines=2600
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1178 |
| `process_role_sample` | 1178 |
| `store_fuse_start` | 236 |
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
| `chromeBrowserPssKb` | {'int': 1178} |
| `chromeGpuPssKb` | {'int': 1178} |
| `chromeOtherPssKb` | {'int': 1178} |
| `chromeProcesses` | {'int': 1178} |
| `chromeProfiles` | {'int': 1178} |
| `chromeRendererMaxPssKb` | {'int': 1178} |
| `chromeRendererPssKb` | {'int': 1178} |
| `chromeRenderers` | {'int': 1178} |
| `chromeTabs` | {'int': 1178} |
| `chromeTabsProbedProfiles` | {'int': 1178} |
| `chromeUtilityPssKb` | {'int': 1178} |
| `desktopPssKb` | {'int': 1178} |
| `hostPssKb` | {'int': 1178} |
| `initMode` | {'str': 1178} |
| `kind` | {'str': 1178} |
| `memAvailableKb` | {'int': 1178} |
| `memTotalKb` | {'int': 1178} |
| `memoryTuning` | {'bool': 1178} |
| `otherPssKb` | {'int': 1178} |
| `processes` | {'int': 1178} |
| `pssFallbackProcesses` | {'int': 1178} |
| `pssShmemKb` | {'int': 1178} |
| `shmemKb` | {'int': 1178} |
| `systemdProcesses` | {'int': 1178} |
| `systemdPssKb` | {'int': 1178} |
| `tmpfsDevShmKb` | {'int': 1178} |
| `tmpfsOtherKb` | {'int': 1178} |
| `tmpfsRunKb` | {'int': 1178} |
| `tmpfsRunUserKb` | {'int': 1178} |
| `tmpfsTailnetKb` | {'int': 1178} |
| `tmpfsTotalUsedKb` | {'int': 1178} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1178} |
| `boundedLogPssKb` | {'int': 1178} |
| `boxNodeOtherPssKb` | {'int': 1178} |
| `boxSystemPssKb` | {'int': 1178} |
| `cookiePersistPssKb` | {'int': 1178} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1178} |
| `desktopOtherPssKb` | {'int': 1178} |
| `egressTunnelPssKb` | {'int': 1178} |
| `execDaemonPrimaryPssKb` | {'int': 1178} |
| `execDaemonWindowProcesses` | {'int': 1178} |
| `execDaemonWindowPssKb` | {'int': 1178} |
| `exitWatchPssKb` | {'int': 1178} |
| `kind` | {'str': 1178} |
| `memoryTuning` | {'bool': 1178} |
| `memoryWatchPssKb` | {'int': 1178} |
| `picomPssKb` | {'int': 1178} |
| `playwrightServerPssKb` | {'int': 1178} |
| `playwrightWorkerPssKb` | {'int': 1178} |
| `sandHostPssKb` | {'int': 1178} |
| `sessionSyncPssKb` | {'int': 1178} |
| `storeFusePssKb` | {'int': 1178} |
| `supervisorPssKb` | {'int': 1178} |
| `systemdJournaldPssKb` | {'int': 1178} |
| `systemdOtherPssKb` | {'int': 1178} |
| `trustAnchorsPssKb` | {'int': 1178} |
| `uaGovernorPssKb` | {'int': 1178} |
| `unrecognizedNodeProcesses` | {'int': 1178} |
| `unrecognizedNodePssKb` | {'int': 1178} |
| `unrecognizedOtherPssKb` | {'int': 1178} |
| `webBotAuthPssKb` | {'int': 1178} |
| `websockifyPssKb` | {'int': 1178} |
| `windowRouterPssKb` | {'int': 1178} |
| `x11vncPssKb` | {'int': 1178} |
| `xfcePanelPssKb` | {'int': 1178} |
| `xfwm4PssKb` | {'int': 1178} |
| `xvfbPssKb` | {'int': 1178} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 236} |
| `kind` | {'str': 236} |
| `source` | {'str': 236} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1178 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
