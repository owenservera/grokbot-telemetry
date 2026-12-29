# sandbox_telemetry_parse — 2026-12-29 07:24:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1161244 lines=1657
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 749 |
| `process_role_sample` | 749 |
| `store_fuse_start` | 151 |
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
| `chromeBrowserPssKb` | {'int': 749} |
| `chromeGpuPssKb` | {'int': 749} |
| `chromeOtherPssKb` | {'int': 749} |
| `chromeProcesses` | {'int': 749} |
| `chromeProfiles` | {'int': 749} |
| `chromeRendererMaxPssKb` | {'int': 749} |
| `chromeRendererPssKb` | {'int': 749} |
| `chromeRenderers` | {'int': 749} |
| `chromeTabs` | {'int': 749} |
| `chromeTabsProbedProfiles` | {'int': 749} |
| `chromeUtilityPssKb` | {'int': 749} |
| `desktopPssKb` | {'int': 749} |
| `hostPssKb` | {'int': 749} |
| `initMode` | {'str': 749} |
| `kind` | {'str': 749} |
| `memAvailableKb` | {'int': 749} |
| `memTotalKb` | {'int': 749} |
| `memoryTuning` | {'bool': 749} |
| `otherPssKb` | {'int': 749} |
| `processes` | {'int': 749} |
| `pssFallbackProcesses` | {'int': 749} |
| `pssShmemKb` | {'int': 749} |
| `shmemKb` | {'int': 749} |
| `systemdProcesses` | {'int': 749} |
| `systemdPssKb` | {'int': 749} |
| `tmpfsDevShmKb` | {'int': 749} |
| `tmpfsOtherKb` | {'int': 749} |
| `tmpfsRunKb` | {'int': 749} |
| `tmpfsRunUserKb` | {'int': 749} |
| `tmpfsTailnetKb` | {'int': 749} |
| `tmpfsTotalUsedKb` | {'int': 749} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 749} |
| `boundedLogPssKb` | {'int': 749} |
| `boxNodeOtherPssKb` | {'int': 749} |
| `boxSystemPssKb` | {'int': 749} |
| `cookiePersistPssKb` | {'int': 749} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 749} |
| `desktopOtherPssKb` | {'int': 749} |
| `egressTunnelPssKb` | {'int': 749} |
| `execDaemonPrimaryPssKb` | {'int': 749} |
| `execDaemonWindowProcesses` | {'int': 749} |
| `execDaemonWindowPssKb` | {'int': 749} |
| `exitWatchPssKb` | {'int': 749} |
| `kind` | {'str': 749} |
| `memoryTuning` | {'bool': 749} |
| `memoryWatchPssKb` | {'int': 749} |
| `picomPssKb` | {'int': 749} |
| `playwrightServerPssKb` | {'int': 749} |
| `playwrightWorkerPssKb` | {'int': 749} |
| `sandHostPssKb` | {'int': 749} |
| `sessionSyncPssKb` | {'int': 749} |
| `storeFusePssKb` | {'int': 749} |
| `supervisorPssKb` | {'int': 749} |
| `systemdJournaldPssKb` | {'int': 749} |
| `systemdOtherPssKb` | {'int': 749} |
| `trustAnchorsPssKb` | {'int': 749} |
| `uaGovernorPssKb` | {'int': 749} |
| `unrecognizedNodeProcesses` | {'int': 749} |
| `unrecognizedNodePssKb` | {'int': 749} |
| `unrecognizedOtherPssKb` | {'int': 749} |
| `webBotAuthPssKb` | {'int': 749} |
| `websockifyPssKb` | {'int': 749} |
| `windowRouterPssKb` | {'int': 749} |
| `x11vncPssKb` | {'int': 749} |
| `xfcePanelPssKb` | {'int': 749} |
| `xfwm4PssKb` | {'int': 749} |
| `xvfbPssKb` | {'int': 749} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 151} |
| `kind` | {'str': 151} |
| `source` | {'str': 151} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=749 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
