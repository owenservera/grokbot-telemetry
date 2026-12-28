# sandbox_telemetry_parse — 2026-12-28 19:15:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=329353 lines=479
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 212 |
| `process_role_sample` | 212 |
| `store_fuse_start` | 47 |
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
| `chromeBrowserPssKb` | {'int': 212} |
| `chromeGpuPssKb` | {'int': 212} |
| `chromeOtherPssKb` | {'int': 212} |
| `chromeProcesses` | {'int': 212} |
| `chromeProfiles` | {'int': 212} |
| `chromeRendererMaxPssKb` | {'int': 212} |
| `chromeRendererPssKb` | {'int': 212} |
| `chromeRenderers` | {'int': 212} |
| `chromeTabs` | {'int': 212} |
| `chromeTabsProbedProfiles` | {'int': 212} |
| `chromeUtilityPssKb` | {'int': 212} |
| `desktopPssKb` | {'int': 212} |
| `hostPssKb` | {'int': 212} |
| `initMode` | {'str': 212} |
| `kind` | {'str': 212} |
| `memAvailableKb` | {'int': 212} |
| `memTotalKb` | {'int': 212} |
| `memoryTuning` | {'bool': 212} |
| `otherPssKb` | {'int': 212} |
| `processes` | {'int': 212} |
| `pssFallbackProcesses` | {'int': 212} |
| `pssShmemKb` | {'int': 212} |
| `shmemKb` | {'int': 212} |
| `systemdProcesses` | {'int': 212} |
| `systemdPssKb` | {'int': 212} |
| `tmpfsDevShmKb` | {'int': 212} |
| `tmpfsOtherKb` | {'int': 212} |
| `tmpfsRunKb` | {'int': 212} |
| `tmpfsRunUserKb` | {'int': 212} |
| `tmpfsTailnetKb` | {'int': 212} |
| `tmpfsTotalUsedKb` | {'int': 212} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 212} |
| `boundedLogPssKb` | {'int': 212} |
| `boxNodeOtherPssKb` | {'int': 212} |
| `boxSystemPssKb` | {'int': 212} |
| `cookiePersistPssKb` | {'int': 212} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 212} |
| `desktopOtherPssKb` | {'int': 212} |
| `egressTunnelPssKb` | {'int': 212} |
| `execDaemonPrimaryPssKb` | {'int': 212} |
| `execDaemonWindowProcesses` | {'int': 212} |
| `execDaemonWindowPssKb` | {'int': 212} |
| `exitWatchPssKb` | {'int': 212} |
| `kind` | {'str': 212} |
| `memoryTuning` | {'bool': 212} |
| `memoryWatchPssKb` | {'int': 212} |
| `picomPssKb` | {'int': 212} |
| `playwrightServerPssKb` | {'int': 212} |
| `playwrightWorkerPssKb` | {'int': 212} |
| `sandHostPssKb` | {'int': 212} |
| `sessionSyncPssKb` | {'int': 212} |
| `storeFusePssKb` | {'int': 212} |
| `supervisorPssKb` | {'int': 212} |
| `systemdJournaldPssKb` | {'int': 212} |
| `systemdOtherPssKb` | {'int': 212} |
| `trustAnchorsPssKb` | {'int': 212} |
| `uaGovernorPssKb` | {'int': 212} |
| `unrecognizedNodeProcesses` | {'int': 212} |
| `unrecognizedNodePssKb` | {'int': 212} |
| `unrecognizedOtherPssKb` | {'int': 212} |
| `webBotAuthPssKb` | {'int': 212} |
| `websockifyPssKb` | {'int': 212} |
| `windowRouterPssKb` | {'int': 212} |
| `x11vncPssKb` | {'int': 212} |
| `xfcePanelPssKb` | {'int': 212} |
| `xfwm4PssKb` | {'int': 212} |
| `xvfbPssKb` | {'int': 212} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 47} |
| `kind` | {'str': 47} |
| `source` | {'str': 47} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=212 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
