# sandbox_telemetry_parse — 2026-12-29 02:52:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=851512 lines=1218
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 549 |
| `process_role_sample` | 549 |
| `store_fuse_start` | 112 |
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
| `chromeBrowserPssKb` | {'int': 549} |
| `chromeGpuPssKb` | {'int': 549} |
| `chromeOtherPssKb` | {'int': 549} |
| `chromeProcesses` | {'int': 549} |
| `chromeProfiles` | {'int': 549} |
| `chromeRendererMaxPssKb` | {'int': 549} |
| `chromeRendererPssKb` | {'int': 549} |
| `chromeRenderers` | {'int': 549} |
| `chromeTabs` | {'int': 549} |
| `chromeTabsProbedProfiles` | {'int': 549} |
| `chromeUtilityPssKb` | {'int': 549} |
| `desktopPssKb` | {'int': 549} |
| `hostPssKb` | {'int': 549} |
| `initMode` | {'str': 549} |
| `kind` | {'str': 549} |
| `memAvailableKb` | {'int': 549} |
| `memTotalKb` | {'int': 549} |
| `memoryTuning` | {'bool': 549} |
| `otherPssKb` | {'int': 549} |
| `processes` | {'int': 549} |
| `pssFallbackProcesses` | {'int': 549} |
| `pssShmemKb` | {'int': 549} |
| `shmemKb` | {'int': 549} |
| `systemdProcesses` | {'int': 549} |
| `systemdPssKb` | {'int': 549} |
| `tmpfsDevShmKb` | {'int': 549} |
| `tmpfsOtherKb` | {'int': 549} |
| `tmpfsRunKb` | {'int': 549} |
| `tmpfsRunUserKb` | {'int': 549} |
| `tmpfsTailnetKb` | {'int': 549} |
| `tmpfsTotalUsedKb` | {'int': 549} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 549} |
| `boundedLogPssKb` | {'int': 549} |
| `boxNodeOtherPssKb` | {'int': 549} |
| `boxSystemPssKb` | {'int': 549} |
| `cookiePersistPssKb` | {'int': 549} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 549} |
| `desktopOtherPssKb` | {'int': 549} |
| `egressTunnelPssKb` | {'int': 549} |
| `execDaemonPrimaryPssKb` | {'int': 549} |
| `execDaemonWindowProcesses` | {'int': 549} |
| `execDaemonWindowPssKb` | {'int': 549} |
| `exitWatchPssKb` | {'int': 549} |
| `kind` | {'str': 549} |
| `memoryTuning` | {'bool': 549} |
| `memoryWatchPssKb` | {'int': 549} |
| `picomPssKb` | {'int': 549} |
| `playwrightServerPssKb` | {'int': 549} |
| `playwrightWorkerPssKb` | {'int': 549} |
| `sandHostPssKb` | {'int': 549} |
| `sessionSyncPssKb` | {'int': 549} |
| `storeFusePssKb` | {'int': 549} |
| `supervisorPssKb` | {'int': 549} |
| `systemdJournaldPssKb` | {'int': 549} |
| `systemdOtherPssKb` | {'int': 549} |
| `trustAnchorsPssKb` | {'int': 549} |
| `uaGovernorPssKb` | {'int': 549} |
| `unrecognizedNodeProcesses` | {'int': 549} |
| `unrecognizedNodePssKb` | {'int': 549} |
| `unrecognizedOtherPssKb` | {'int': 549} |
| `webBotAuthPssKb` | {'int': 549} |
| `websockifyPssKb` | {'int': 549} |
| `windowRouterPssKb` | {'int': 549} |
| `x11vncPssKb` | {'int': 549} |
| `xfcePanelPssKb` | {'int': 549} |
| `xfwm4PssKb` | {'int': 549} |
| `xvfbPssKb` | {'int': 549} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 112} |
| `kind` | {'str': 112} |
| `source` | {'str': 112} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=549 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
