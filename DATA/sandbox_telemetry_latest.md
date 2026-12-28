# sandbox_telemetry_parse — 2026-12-28 20:08:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=388194 lines=562
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 250 |
| `process_role_sample` | 250 |
| `store_fuse_start` | 54 |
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
| `chromeBrowserPssKb` | {'int': 250} |
| `chromeGpuPssKb` | {'int': 250} |
| `chromeOtherPssKb` | {'int': 250} |
| `chromeProcesses` | {'int': 250} |
| `chromeProfiles` | {'int': 250} |
| `chromeRendererMaxPssKb` | {'int': 250} |
| `chromeRendererPssKb` | {'int': 250} |
| `chromeRenderers` | {'int': 250} |
| `chromeTabs` | {'int': 250} |
| `chromeTabsProbedProfiles` | {'int': 250} |
| `chromeUtilityPssKb` | {'int': 250} |
| `desktopPssKb` | {'int': 250} |
| `hostPssKb` | {'int': 250} |
| `initMode` | {'str': 250} |
| `kind` | {'str': 250} |
| `memAvailableKb` | {'int': 250} |
| `memTotalKb` | {'int': 250} |
| `memoryTuning` | {'bool': 250} |
| `otherPssKb` | {'int': 250} |
| `processes` | {'int': 250} |
| `pssFallbackProcesses` | {'int': 250} |
| `pssShmemKb` | {'int': 250} |
| `shmemKb` | {'int': 250} |
| `systemdProcesses` | {'int': 250} |
| `systemdPssKb` | {'int': 250} |
| `tmpfsDevShmKb` | {'int': 250} |
| `tmpfsOtherKb` | {'int': 250} |
| `tmpfsRunKb` | {'int': 250} |
| `tmpfsRunUserKb` | {'int': 250} |
| `tmpfsTailnetKb` | {'int': 250} |
| `tmpfsTotalUsedKb` | {'int': 250} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 250} |
| `boundedLogPssKb` | {'int': 250} |
| `boxNodeOtherPssKb` | {'int': 250} |
| `boxSystemPssKb` | {'int': 250} |
| `cookiePersistPssKb` | {'int': 250} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 250} |
| `desktopOtherPssKb` | {'int': 250} |
| `egressTunnelPssKb` | {'int': 250} |
| `execDaemonPrimaryPssKb` | {'int': 250} |
| `execDaemonWindowProcesses` | {'int': 250} |
| `execDaemonWindowPssKb` | {'int': 250} |
| `exitWatchPssKb` | {'int': 250} |
| `kind` | {'str': 250} |
| `memoryTuning` | {'bool': 250} |
| `memoryWatchPssKb` | {'int': 250} |
| `picomPssKb` | {'int': 250} |
| `playwrightServerPssKb` | {'int': 250} |
| `playwrightWorkerPssKb` | {'int': 250} |
| `sandHostPssKb` | {'int': 250} |
| `sessionSyncPssKb` | {'int': 250} |
| `storeFusePssKb` | {'int': 250} |
| `supervisorPssKb` | {'int': 250} |
| `systemdJournaldPssKb` | {'int': 250} |
| `systemdOtherPssKb` | {'int': 250} |
| `trustAnchorsPssKb` | {'int': 250} |
| `uaGovernorPssKb` | {'int': 250} |
| `unrecognizedNodeProcesses` | {'int': 250} |
| `unrecognizedNodePssKb` | {'int': 250} |
| `unrecognizedOtherPssKb` | {'int': 250} |
| `webBotAuthPssKb` | {'int': 250} |
| `websockifyPssKb` | {'int': 250} |
| `windowRouterPssKb` | {'int': 250} |
| `x11vncPssKb` | {'int': 250} |
| `xfcePanelPssKb` | {'int': 250} |
| `xfwm4PssKb` | {'int': 250} |
| `xvfbPssKb` | {'int': 250} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 54} |
| `kind` | {'str': 54} |
| `source` | {'str': 54} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=250 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
