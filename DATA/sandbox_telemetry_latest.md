# sandbox_telemetry_parse — 2026-12-28 21:01:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=445556 lines=644
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 287 |
| `process_role_sample` | 287 |
| `store_fuse_start` | 62 |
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
| `chromeBrowserPssKb` | {'int': 287} |
| `chromeGpuPssKb` | {'int': 287} |
| `chromeOtherPssKb` | {'int': 287} |
| `chromeProcesses` | {'int': 287} |
| `chromeProfiles` | {'int': 287} |
| `chromeRendererMaxPssKb` | {'int': 287} |
| `chromeRendererPssKb` | {'int': 287} |
| `chromeRenderers` | {'int': 287} |
| `chromeTabs` | {'int': 287} |
| `chromeTabsProbedProfiles` | {'int': 287} |
| `chromeUtilityPssKb` | {'int': 287} |
| `desktopPssKb` | {'int': 287} |
| `hostPssKb` | {'int': 287} |
| `initMode` | {'str': 287} |
| `kind` | {'str': 287} |
| `memAvailableKb` | {'int': 287} |
| `memTotalKb` | {'int': 287} |
| `memoryTuning` | {'bool': 287} |
| `otherPssKb` | {'int': 287} |
| `processes` | {'int': 287} |
| `pssFallbackProcesses` | {'int': 287} |
| `pssShmemKb` | {'int': 287} |
| `shmemKb` | {'int': 287} |
| `systemdProcesses` | {'int': 287} |
| `systemdPssKb` | {'int': 287} |
| `tmpfsDevShmKb` | {'int': 287} |
| `tmpfsOtherKb` | {'int': 287} |
| `tmpfsRunKb` | {'int': 287} |
| `tmpfsRunUserKb` | {'int': 287} |
| `tmpfsTailnetKb` | {'int': 287} |
| `tmpfsTotalUsedKb` | {'int': 287} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 287} |
| `boundedLogPssKb` | {'int': 287} |
| `boxNodeOtherPssKb` | {'int': 287} |
| `boxSystemPssKb` | {'int': 287} |
| `cookiePersistPssKb` | {'int': 287} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 287} |
| `desktopOtherPssKb` | {'int': 287} |
| `egressTunnelPssKb` | {'int': 287} |
| `execDaemonPrimaryPssKb` | {'int': 287} |
| `execDaemonWindowProcesses` | {'int': 287} |
| `execDaemonWindowPssKb` | {'int': 287} |
| `exitWatchPssKb` | {'int': 287} |
| `kind` | {'str': 287} |
| `memoryTuning` | {'bool': 287} |
| `memoryWatchPssKb` | {'int': 287} |
| `picomPssKb` | {'int': 287} |
| `playwrightServerPssKb` | {'int': 287} |
| `playwrightWorkerPssKb` | {'int': 287} |
| `sandHostPssKb` | {'int': 287} |
| `sessionSyncPssKb` | {'int': 287} |
| `storeFusePssKb` | {'int': 287} |
| `supervisorPssKb` | {'int': 287} |
| `systemdJournaldPssKb` | {'int': 287} |
| `systemdOtherPssKb` | {'int': 287} |
| `trustAnchorsPssKb` | {'int': 287} |
| `uaGovernorPssKb` | {'int': 287} |
| `unrecognizedNodeProcesses` | {'int': 287} |
| `unrecognizedNodePssKb` | {'int': 287} |
| `unrecognizedOtherPssKb` | {'int': 287} |
| `webBotAuthPssKb` | {'int': 287} |
| `websockifyPssKb` | {'int': 287} |
| `windowRouterPssKb` | {'int': 287} |
| `x11vncPssKb` | {'int': 287} |
| `xfcePanelPssKb` | {'int': 287} |
| `xfwm4PssKb` | {'int': 287} |
| `xvfbPssKb` | {'int': 287} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 62} |
| `kind` | {'str': 62} |
| `source` | {'str': 62} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=287 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
