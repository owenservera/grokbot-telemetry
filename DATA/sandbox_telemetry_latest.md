# sandbox_telemetry_parse — 2026-12-28 18:20:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=271787 lines=394
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 175 |
| `process_role_sample` | 175 |
| `store_fuse_start` | 36 |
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
| `chromeBrowserPssKb` | {'int': 175} |
| `chromeGpuPssKb` | {'int': 175} |
| `chromeOtherPssKb` | {'int': 175} |
| `chromeProcesses` | {'int': 175} |
| `chromeProfiles` | {'int': 175} |
| `chromeRendererMaxPssKb` | {'int': 175} |
| `chromeRendererPssKb` | {'int': 175} |
| `chromeRenderers` | {'int': 175} |
| `chromeTabs` | {'int': 175} |
| `chromeTabsProbedProfiles` | {'int': 175} |
| `chromeUtilityPssKb` | {'int': 175} |
| `desktopPssKb` | {'int': 175} |
| `hostPssKb` | {'int': 175} |
| `initMode` | {'str': 175} |
| `kind` | {'str': 175} |
| `memAvailableKb` | {'int': 175} |
| `memTotalKb` | {'int': 175} |
| `memoryTuning` | {'bool': 175} |
| `otherPssKb` | {'int': 175} |
| `processes` | {'int': 175} |
| `pssFallbackProcesses` | {'int': 175} |
| `pssShmemKb` | {'int': 175} |
| `shmemKb` | {'int': 175} |
| `systemdProcesses` | {'int': 175} |
| `systemdPssKb` | {'int': 175} |
| `tmpfsDevShmKb` | {'int': 175} |
| `tmpfsOtherKb` | {'int': 175} |
| `tmpfsRunKb` | {'int': 175} |
| `tmpfsRunUserKb` | {'int': 175} |
| `tmpfsTailnetKb` | {'int': 175} |
| `tmpfsTotalUsedKb` | {'int': 175} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 175} |
| `boundedLogPssKb` | {'int': 175} |
| `boxNodeOtherPssKb` | {'int': 175} |
| `boxSystemPssKb` | {'int': 175} |
| `cookiePersistPssKb` | {'int': 175} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 175} |
| `desktopOtherPssKb` | {'int': 175} |
| `egressTunnelPssKb` | {'int': 175} |
| `execDaemonPrimaryPssKb` | {'int': 175} |
| `execDaemonWindowProcesses` | {'int': 175} |
| `execDaemonWindowPssKb` | {'int': 175} |
| `exitWatchPssKb` | {'int': 175} |
| `kind` | {'str': 175} |
| `memoryTuning` | {'bool': 175} |
| `memoryWatchPssKb` | {'int': 175} |
| `picomPssKb` | {'int': 175} |
| `playwrightServerPssKb` | {'int': 175} |
| `playwrightWorkerPssKb` | {'int': 175} |
| `sandHostPssKb` | {'int': 175} |
| `sessionSyncPssKb` | {'int': 175} |
| `storeFusePssKb` | {'int': 175} |
| `supervisorPssKb` | {'int': 175} |
| `systemdJournaldPssKb` | {'int': 175} |
| `systemdOtherPssKb` | {'int': 175} |
| `trustAnchorsPssKb` | {'int': 175} |
| `uaGovernorPssKb` | {'int': 175} |
| `unrecognizedNodeProcesses` | {'int': 175} |
| `unrecognizedNodePssKb` | {'int': 175} |
| `unrecognizedOtherPssKb` | {'int': 175} |
| `webBotAuthPssKb` | {'int': 175} |
| `websockifyPssKb` | {'int': 175} |
| `windowRouterPssKb` | {'int': 175} |
| `x11vncPssKb` | {'int': 175} |
| `xfcePanelPssKb` | {'int': 175} |
| `xfwm4PssKb` | {'int': 175} |
| `xvfbPssKb` | {'int': 175} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 36} |
| `kind` | {'str': 36} |
| `source` | {'str': 36} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=175 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
