# sandbox_telemetry_parse — 2026-12-29 17:29:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1819344 lines=2592
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1174 |
| `process_role_sample` | 1174 |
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
| `chromeBrowserPssKb` | {'int': 1174} |
| `chromeGpuPssKb` | {'int': 1174} |
| `chromeOtherPssKb` | {'int': 1174} |
| `chromeProcesses` | {'int': 1174} |
| `chromeProfiles` | {'int': 1174} |
| `chromeRendererMaxPssKb` | {'int': 1174} |
| `chromeRendererPssKb` | {'int': 1174} |
| `chromeRenderers` | {'int': 1174} |
| `chromeTabs` | {'int': 1174} |
| `chromeTabsProbedProfiles` | {'int': 1174} |
| `chromeUtilityPssKb` | {'int': 1174} |
| `desktopPssKb` | {'int': 1174} |
| `hostPssKb` | {'int': 1174} |
| `initMode` | {'str': 1174} |
| `kind` | {'str': 1174} |
| `memAvailableKb` | {'int': 1174} |
| `memTotalKb` | {'int': 1174} |
| `memoryTuning` | {'bool': 1174} |
| `otherPssKb` | {'int': 1174} |
| `processes` | {'int': 1174} |
| `pssFallbackProcesses` | {'int': 1174} |
| `pssShmemKb` | {'int': 1174} |
| `shmemKb` | {'int': 1174} |
| `systemdProcesses` | {'int': 1174} |
| `systemdPssKb` | {'int': 1174} |
| `tmpfsDevShmKb` | {'int': 1174} |
| `tmpfsOtherKb` | {'int': 1174} |
| `tmpfsRunKb` | {'int': 1174} |
| `tmpfsRunUserKb` | {'int': 1174} |
| `tmpfsTailnetKb` | {'int': 1174} |
| `tmpfsTotalUsedKb` | {'int': 1174} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1174} |
| `boundedLogPssKb` | {'int': 1174} |
| `boxNodeOtherPssKb` | {'int': 1174} |
| `boxSystemPssKb` | {'int': 1174} |
| `cookiePersistPssKb` | {'int': 1174} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1174} |
| `desktopOtherPssKb` | {'int': 1174} |
| `egressTunnelPssKb` | {'int': 1174} |
| `execDaemonPrimaryPssKb` | {'int': 1174} |
| `execDaemonWindowProcesses` | {'int': 1174} |
| `execDaemonWindowPssKb` | {'int': 1174} |
| `exitWatchPssKb` | {'int': 1174} |
| `kind` | {'str': 1174} |
| `memoryTuning` | {'bool': 1174} |
| `memoryWatchPssKb` | {'int': 1174} |
| `picomPssKb` | {'int': 1174} |
| `playwrightServerPssKb` | {'int': 1174} |
| `playwrightWorkerPssKb` | {'int': 1174} |
| `sandHostPssKb` | {'int': 1174} |
| `sessionSyncPssKb` | {'int': 1174} |
| `storeFusePssKb` | {'int': 1174} |
| `supervisorPssKb` | {'int': 1174} |
| `systemdJournaldPssKb` | {'int': 1174} |
| `systemdOtherPssKb` | {'int': 1174} |
| `trustAnchorsPssKb` | {'int': 1174} |
| `uaGovernorPssKb` | {'int': 1174} |
| `unrecognizedNodeProcesses` | {'int': 1174} |
| `unrecognizedNodePssKb` | {'int': 1174} |
| `unrecognizedOtherPssKb` | {'int': 1174} |
| `webBotAuthPssKb` | {'int': 1174} |
| `websockifyPssKb` | {'int': 1174} |
| `windowRouterPssKb` | {'int': 1174} |
| `x11vncPssKb` | {'int': 1174} |
| `xfcePanelPssKb` | {'int': 1174} |
| `xfwm4PssKb` | {'int': 1174} |
| `xvfbPssKb` | {'int': 1174} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 236} |
| `kind` | {'str': 236} |
| `source` | {'str': 236} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1174 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
