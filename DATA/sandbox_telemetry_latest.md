# sandbox_telemetry_parse — 2026-12-31 06:21:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4259704 lines=6060
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2749 |
| `process_role_sample` | 2749 |
| `store_fuse_start` | 550 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2749} |
| `chromeGpuPssKb` | {'int': 2749} |
| `chromeOtherPssKb` | {'int': 2749} |
| `chromeProcesses` | {'int': 2749} |
| `chromeProfiles` | {'int': 2749} |
| `chromeRendererMaxPssKb` | {'int': 2749} |
| `chromeRendererPssKb` | {'int': 2749} |
| `chromeRenderers` | {'int': 2749} |
| `chromeTabs` | {'int': 2749} |
| `chromeTabsProbedProfiles` | {'int': 2749} |
| `chromeUtilityPssKb` | {'int': 2749} |
| `desktopPssKb` | {'int': 2749} |
| `hostPssKb` | {'int': 2749} |
| `initMode` | {'str': 2749} |
| `kind` | {'str': 2749} |
| `memAvailableKb` | {'int': 2749} |
| `memTotalKb` | {'int': 2749} |
| `memoryTuning` | {'bool': 2749} |
| `otherPssKb` | {'int': 2749} |
| `processes` | {'int': 2749} |
| `pssFallbackProcesses` | {'int': 2749} |
| `pssShmemKb` | {'int': 2749} |
| `shmemKb` | {'int': 2749} |
| `systemdProcesses` | {'int': 2749} |
| `systemdPssKb` | {'int': 2749} |
| `tmpfsDevShmKb` | {'int': 2749} |
| `tmpfsOtherKb` | {'int': 2749} |
| `tmpfsRunKb` | {'int': 2749} |
| `tmpfsRunUserKb` | {'int': 2749} |
| `tmpfsTailnetKb` | {'int': 2749} |
| `tmpfsTotalUsedKb` | {'int': 2749} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2749} |
| `boundedLogPssKb` | {'int': 2749} |
| `boxNodeOtherPssKb` | {'int': 2749} |
| `boxSystemPssKb` | {'int': 2749} |
| `cookiePersistPssKb` | {'int': 2749} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2749} |
| `desktopOtherPssKb` | {'int': 2749} |
| `egressTunnelPssKb` | {'int': 2749} |
| `execDaemonPrimaryPssKb` | {'int': 2749} |
| `execDaemonWindowProcesses` | {'int': 2749} |
| `execDaemonWindowPssKb` | {'int': 2749} |
| `exitWatchPssKb` | {'int': 2749} |
| `kind` | {'str': 2749} |
| `memoryTuning` | {'bool': 2749} |
| `memoryWatchPssKb` | {'int': 2749} |
| `picomPssKb` | {'int': 2749} |
| `playwrightServerPssKb` | {'int': 2749} |
| `playwrightWorkerPssKb` | {'int': 2749} |
| `sandHostPssKb` | {'int': 2749} |
| `sessionSyncPssKb` | {'int': 2749} |
| `storeFusePssKb` | {'int': 2749} |
| `supervisorPssKb` | {'int': 2749} |
| `systemdJournaldPssKb` | {'int': 2749} |
| `systemdOtherPssKb` | {'int': 2749} |
| `trustAnchorsPssKb` | {'int': 2749} |
| `uaGovernorPssKb` | {'int': 2749} |
| `unrecognizedNodeProcesses` | {'int': 2749} |
| `unrecognizedNodePssKb` | {'int': 2749} |
| `unrecognizedOtherPssKb` | {'int': 2749} |
| `webBotAuthPssKb` | {'int': 2749} |
| `websockifyPssKb` | {'int': 2749} |
| `windowRouterPssKb` | {'int': 2749} |
| `x11vncPssKb` | {'int': 2749} |
| `xfcePanelPssKb` | {'int': 2749} |
| `xfwm4PssKb` | {'int': 2749} |
| `xvfbPssKb` | {'int': 2749} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 550} |
| `kind` | {'str': 550} |
| `source` | {'str': 550} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2749 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
