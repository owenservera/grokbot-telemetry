# sandbox_telemetry_parse — 2026-12-30 17:15:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3406778 lines=4839
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2199 |
| `process_role_sample` | 2199 |
| `store_fuse_start` | 433 |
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
| `chromeBrowserPssKb` | {'int': 2199} |
| `chromeGpuPssKb` | {'int': 2199} |
| `chromeOtherPssKb` | {'int': 2199} |
| `chromeProcesses` | {'int': 2199} |
| `chromeProfiles` | {'int': 2199} |
| `chromeRendererMaxPssKb` | {'int': 2199} |
| `chromeRendererPssKb` | {'int': 2199} |
| `chromeRenderers` | {'int': 2199} |
| `chromeTabs` | {'int': 2199} |
| `chromeTabsProbedProfiles` | {'int': 2199} |
| `chromeUtilityPssKb` | {'int': 2199} |
| `desktopPssKb` | {'int': 2199} |
| `hostPssKb` | {'int': 2199} |
| `initMode` | {'str': 2199} |
| `kind` | {'str': 2199} |
| `memAvailableKb` | {'int': 2199} |
| `memTotalKb` | {'int': 2199} |
| `memoryTuning` | {'bool': 2199} |
| `otherPssKb` | {'int': 2199} |
| `processes` | {'int': 2199} |
| `pssFallbackProcesses` | {'int': 2199} |
| `pssShmemKb` | {'int': 2199} |
| `shmemKb` | {'int': 2199} |
| `systemdProcesses` | {'int': 2199} |
| `systemdPssKb` | {'int': 2199} |
| `tmpfsDevShmKb` | {'int': 2199} |
| `tmpfsOtherKb` | {'int': 2199} |
| `tmpfsRunKb` | {'int': 2199} |
| `tmpfsRunUserKb` | {'int': 2199} |
| `tmpfsTailnetKb` | {'int': 2199} |
| `tmpfsTotalUsedKb` | {'int': 2199} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2199} |
| `boundedLogPssKb` | {'int': 2199} |
| `boxNodeOtherPssKb` | {'int': 2199} |
| `boxSystemPssKb` | {'int': 2199} |
| `cookiePersistPssKb` | {'int': 2199} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2199} |
| `desktopOtherPssKb` | {'int': 2199} |
| `egressTunnelPssKb` | {'int': 2199} |
| `execDaemonPrimaryPssKb` | {'int': 2199} |
| `execDaemonWindowProcesses` | {'int': 2199} |
| `execDaemonWindowPssKb` | {'int': 2199} |
| `exitWatchPssKb` | {'int': 2199} |
| `kind` | {'str': 2199} |
| `memoryTuning` | {'bool': 2199} |
| `memoryWatchPssKb` | {'int': 2199} |
| `picomPssKb` | {'int': 2199} |
| `playwrightServerPssKb` | {'int': 2199} |
| `playwrightWorkerPssKb` | {'int': 2199} |
| `sandHostPssKb` | {'int': 2199} |
| `sessionSyncPssKb` | {'int': 2199} |
| `storeFusePssKb` | {'int': 2199} |
| `supervisorPssKb` | {'int': 2199} |
| `systemdJournaldPssKb` | {'int': 2199} |
| `systemdOtherPssKb` | {'int': 2199} |
| `trustAnchorsPssKb` | {'int': 2199} |
| `uaGovernorPssKb` | {'int': 2199} |
| `unrecognizedNodeProcesses` | {'int': 2199} |
| `unrecognizedNodePssKb` | {'int': 2199} |
| `unrecognizedOtherPssKb` | {'int': 2199} |
| `webBotAuthPssKb` | {'int': 2199} |
| `websockifyPssKb` | {'int': 2199} |
| `windowRouterPssKb` | {'int': 2199} |
| `x11vncPssKb` | {'int': 2199} |
| `xfcePanelPssKb` | {'int': 2199} |
| `xfwm4PssKb` | {'int': 2199} |
| `xvfbPssKb` | {'int': 2199} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 433} |
| `kind` | {'str': 433} |
| `source` | {'str': 433} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2199 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
