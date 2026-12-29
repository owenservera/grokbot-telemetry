# sandbox_telemetry_parse — 2026-12-29 09:12:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1266432 lines=1805
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 817 |
| `process_role_sample` | 817 |
| `store_fuse_start` | 163 |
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
| `chromeBrowserPssKb` | {'int': 817} |
| `chromeGpuPssKb` | {'int': 817} |
| `chromeOtherPssKb` | {'int': 817} |
| `chromeProcesses` | {'int': 817} |
| `chromeProfiles` | {'int': 817} |
| `chromeRendererMaxPssKb` | {'int': 817} |
| `chromeRendererPssKb` | {'int': 817} |
| `chromeRenderers` | {'int': 817} |
| `chromeTabs` | {'int': 817} |
| `chromeTabsProbedProfiles` | {'int': 817} |
| `chromeUtilityPssKb` | {'int': 817} |
| `desktopPssKb` | {'int': 817} |
| `hostPssKb` | {'int': 817} |
| `initMode` | {'str': 817} |
| `kind` | {'str': 817} |
| `memAvailableKb` | {'int': 817} |
| `memTotalKb` | {'int': 817} |
| `memoryTuning` | {'bool': 817} |
| `otherPssKb` | {'int': 817} |
| `processes` | {'int': 817} |
| `pssFallbackProcesses` | {'int': 817} |
| `pssShmemKb` | {'int': 817} |
| `shmemKb` | {'int': 817} |
| `systemdProcesses` | {'int': 817} |
| `systemdPssKb` | {'int': 817} |
| `tmpfsDevShmKb` | {'int': 817} |
| `tmpfsOtherKb` | {'int': 817} |
| `tmpfsRunKb` | {'int': 817} |
| `tmpfsRunUserKb` | {'int': 817} |
| `tmpfsTailnetKb` | {'int': 817} |
| `tmpfsTotalUsedKb` | {'int': 817} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 817} |
| `boundedLogPssKb` | {'int': 817} |
| `boxNodeOtherPssKb` | {'int': 817} |
| `boxSystemPssKb` | {'int': 817} |
| `cookiePersistPssKb` | {'int': 817} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 817} |
| `desktopOtherPssKb` | {'int': 817} |
| `egressTunnelPssKb` | {'int': 817} |
| `execDaemonPrimaryPssKb` | {'int': 817} |
| `execDaemonWindowProcesses` | {'int': 817} |
| `execDaemonWindowPssKb` | {'int': 817} |
| `exitWatchPssKb` | {'int': 817} |
| `kind` | {'str': 817} |
| `memoryTuning` | {'bool': 817} |
| `memoryWatchPssKb` | {'int': 817} |
| `picomPssKb` | {'int': 817} |
| `playwrightServerPssKb` | {'int': 817} |
| `playwrightWorkerPssKb` | {'int': 817} |
| `sandHostPssKb` | {'int': 817} |
| `sessionSyncPssKb` | {'int': 817} |
| `storeFusePssKb` | {'int': 817} |
| `supervisorPssKb` | {'int': 817} |
| `systemdJournaldPssKb` | {'int': 817} |
| `systemdOtherPssKb` | {'int': 817} |
| `trustAnchorsPssKb` | {'int': 817} |
| `uaGovernorPssKb` | {'int': 817} |
| `unrecognizedNodeProcesses` | {'int': 817} |
| `unrecognizedNodePssKb` | {'int': 817} |
| `unrecognizedOtherPssKb` | {'int': 817} |
| `webBotAuthPssKb` | {'int': 817} |
| `websockifyPssKb` | {'int': 817} |
| `windowRouterPssKb` | {'int': 817} |
| `x11vncPssKb` | {'int': 817} |
| `xfcePanelPssKb` | {'int': 817} |
| `xfwm4PssKb` | {'int': 817} |
| `xvfbPssKb` | {'int': 817} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 163} |
| `kind` | {'str': 163} |
| `source` | {'str': 163} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=817 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
