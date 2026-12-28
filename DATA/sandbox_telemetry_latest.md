# sandbox_telemetry_parse — 2026-12-28 18:01:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=253095 lines=366
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 163 |
| `process_role_sample` | 163 |
| `store_fuse_start` | 32 |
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
| `chromeBrowserPssKb` | {'int': 163} |
| `chromeGpuPssKb` | {'int': 163} |
| `chromeOtherPssKb` | {'int': 163} |
| `chromeProcesses` | {'int': 163} |
| `chromeProfiles` | {'int': 163} |
| `chromeRendererMaxPssKb` | {'int': 163} |
| `chromeRendererPssKb` | {'int': 163} |
| `chromeRenderers` | {'int': 163} |
| `chromeTabs` | {'int': 163} |
| `chromeTabsProbedProfiles` | {'int': 163} |
| `chromeUtilityPssKb` | {'int': 163} |
| `desktopPssKb` | {'int': 163} |
| `hostPssKb` | {'int': 163} |
| `initMode` | {'str': 163} |
| `kind` | {'str': 163} |
| `memAvailableKb` | {'int': 163} |
| `memTotalKb` | {'int': 163} |
| `memoryTuning` | {'bool': 163} |
| `otherPssKb` | {'int': 163} |
| `processes` | {'int': 163} |
| `pssFallbackProcesses` | {'int': 163} |
| `pssShmemKb` | {'int': 163} |
| `shmemKb` | {'int': 163} |
| `systemdProcesses` | {'int': 163} |
| `systemdPssKb` | {'int': 163} |
| `tmpfsDevShmKb` | {'int': 163} |
| `tmpfsOtherKb` | {'int': 163} |
| `tmpfsRunKb` | {'int': 163} |
| `tmpfsRunUserKb` | {'int': 163} |
| `tmpfsTailnetKb` | {'int': 163} |
| `tmpfsTotalUsedKb` | {'int': 163} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 163} |
| `boundedLogPssKb` | {'int': 163} |
| `boxNodeOtherPssKb` | {'int': 163} |
| `boxSystemPssKb` | {'int': 163} |
| `cookiePersistPssKb` | {'int': 163} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 163} |
| `desktopOtherPssKb` | {'int': 163} |
| `egressTunnelPssKb` | {'int': 163} |
| `execDaemonPrimaryPssKb` | {'int': 163} |
| `execDaemonWindowProcesses` | {'int': 163} |
| `execDaemonWindowPssKb` | {'int': 163} |
| `exitWatchPssKb` | {'int': 163} |
| `kind` | {'str': 163} |
| `memoryTuning` | {'bool': 163} |
| `memoryWatchPssKb` | {'int': 163} |
| `picomPssKb` | {'int': 163} |
| `playwrightServerPssKb` | {'int': 163} |
| `playwrightWorkerPssKb` | {'int': 163} |
| `sandHostPssKb` | {'int': 163} |
| `sessionSyncPssKb` | {'int': 163} |
| `storeFusePssKb` | {'int': 163} |
| `supervisorPssKb` | {'int': 163} |
| `systemdJournaldPssKb` | {'int': 163} |
| `systemdOtherPssKb` | {'int': 163} |
| `trustAnchorsPssKb` | {'int': 163} |
| `uaGovernorPssKb` | {'int': 163} |
| `unrecognizedNodeProcesses` | {'int': 163} |
| `unrecognizedNodePssKb` | {'int': 163} |
| `unrecognizedOtherPssKb` | {'int': 163} |
| `webBotAuthPssKb` | {'int': 163} |
| `websockifyPssKb` | {'int': 163} |
| `windowRouterPssKb` | {'int': 163} |
| `x11vncPssKb` | {'int': 163} |
| `xfcePanelPssKb` | {'int': 163} |
| `xfwm4PssKb` | {'int': 163} |
| `xvfbPssKb` | {'int': 163} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 32} |
| `kind` | {'str': 32} |
| `source` | {'str': 32} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=163 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
