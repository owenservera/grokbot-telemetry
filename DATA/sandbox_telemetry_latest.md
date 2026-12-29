# sandbox_telemetry_parse — 2026-12-29 10:56:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1390418 lines=1982
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 897 |
| `process_role_sample` | 897 |
| `store_fuse_start` | 180 |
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
| `chromeBrowserPssKb` | {'int': 897} |
| `chromeGpuPssKb` | {'int': 897} |
| `chromeOtherPssKb` | {'int': 897} |
| `chromeProcesses` | {'int': 897} |
| `chromeProfiles` | {'int': 897} |
| `chromeRendererMaxPssKb` | {'int': 897} |
| `chromeRendererPssKb` | {'int': 897} |
| `chromeRenderers` | {'int': 897} |
| `chromeTabs` | {'int': 897} |
| `chromeTabsProbedProfiles` | {'int': 897} |
| `chromeUtilityPssKb` | {'int': 897} |
| `desktopPssKb` | {'int': 897} |
| `hostPssKb` | {'int': 897} |
| `initMode` | {'str': 897} |
| `kind` | {'str': 897} |
| `memAvailableKb` | {'int': 897} |
| `memTotalKb` | {'int': 897} |
| `memoryTuning` | {'bool': 897} |
| `otherPssKb` | {'int': 897} |
| `processes` | {'int': 897} |
| `pssFallbackProcesses` | {'int': 897} |
| `pssShmemKb` | {'int': 897} |
| `shmemKb` | {'int': 897} |
| `systemdProcesses` | {'int': 897} |
| `systemdPssKb` | {'int': 897} |
| `tmpfsDevShmKb` | {'int': 897} |
| `tmpfsOtherKb` | {'int': 897} |
| `tmpfsRunKb` | {'int': 897} |
| `tmpfsRunUserKb` | {'int': 897} |
| `tmpfsTailnetKb` | {'int': 897} |
| `tmpfsTotalUsedKb` | {'int': 897} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 897} |
| `boundedLogPssKb` | {'int': 897} |
| `boxNodeOtherPssKb` | {'int': 897} |
| `boxSystemPssKb` | {'int': 897} |
| `cookiePersistPssKb` | {'int': 897} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 897} |
| `desktopOtherPssKb` | {'int': 897} |
| `egressTunnelPssKb` | {'int': 897} |
| `execDaemonPrimaryPssKb` | {'int': 897} |
| `execDaemonWindowProcesses` | {'int': 897} |
| `execDaemonWindowPssKb` | {'int': 897} |
| `exitWatchPssKb` | {'int': 897} |
| `kind` | {'str': 897} |
| `memoryTuning` | {'bool': 897} |
| `memoryWatchPssKb` | {'int': 897} |
| `picomPssKb` | {'int': 897} |
| `playwrightServerPssKb` | {'int': 897} |
| `playwrightWorkerPssKb` | {'int': 897} |
| `sandHostPssKb` | {'int': 897} |
| `sessionSyncPssKb` | {'int': 897} |
| `storeFusePssKb` | {'int': 897} |
| `supervisorPssKb` | {'int': 897} |
| `systemdJournaldPssKb` | {'int': 897} |
| `systemdOtherPssKb` | {'int': 897} |
| `trustAnchorsPssKb` | {'int': 897} |
| `uaGovernorPssKb` | {'int': 897} |
| `unrecognizedNodeProcesses` | {'int': 897} |
| `unrecognizedNodePssKb` | {'int': 897} |
| `unrecognizedOtherPssKb` | {'int': 897} |
| `webBotAuthPssKb` | {'int': 897} |
| `websockifyPssKb` | {'int': 897} |
| `windowRouterPssKb` | {'int': 897} |
| `x11vncPssKb` | {'int': 897} |
| `xfcePanelPssKb` | {'int': 897} |
| `xfwm4PssKb` | {'int': 897} |
| `xvfbPssKb` | {'int': 897} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 180} |
| `kind` | {'str': 180} |
| `source` | {'str': 180} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=897 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
