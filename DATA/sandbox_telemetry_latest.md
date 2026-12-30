# sandbox_telemetry_parse — 2026-12-30 18:23:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3474998 lines=4937
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2243 |
| `process_role_sample` | 2243 |
| `store_fuse_start` | 443 |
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
| `chromeBrowserPssKb` | {'int': 2243} |
| `chromeGpuPssKb` | {'int': 2243} |
| `chromeOtherPssKb` | {'int': 2243} |
| `chromeProcesses` | {'int': 2243} |
| `chromeProfiles` | {'int': 2243} |
| `chromeRendererMaxPssKb` | {'int': 2243} |
| `chromeRendererPssKb` | {'int': 2243} |
| `chromeRenderers` | {'int': 2243} |
| `chromeTabs` | {'int': 2243} |
| `chromeTabsProbedProfiles` | {'int': 2243} |
| `chromeUtilityPssKb` | {'int': 2243} |
| `desktopPssKb` | {'int': 2243} |
| `hostPssKb` | {'int': 2243} |
| `initMode` | {'str': 2243} |
| `kind` | {'str': 2243} |
| `memAvailableKb` | {'int': 2243} |
| `memTotalKb` | {'int': 2243} |
| `memoryTuning` | {'bool': 2243} |
| `otherPssKb` | {'int': 2243} |
| `processes` | {'int': 2243} |
| `pssFallbackProcesses` | {'int': 2243} |
| `pssShmemKb` | {'int': 2243} |
| `shmemKb` | {'int': 2243} |
| `systemdProcesses` | {'int': 2243} |
| `systemdPssKb` | {'int': 2243} |
| `tmpfsDevShmKb` | {'int': 2243} |
| `tmpfsOtherKb` | {'int': 2243} |
| `tmpfsRunKb` | {'int': 2243} |
| `tmpfsRunUserKb` | {'int': 2243} |
| `tmpfsTailnetKb` | {'int': 2243} |
| `tmpfsTotalUsedKb` | {'int': 2243} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2243} |
| `boundedLogPssKb` | {'int': 2243} |
| `boxNodeOtherPssKb` | {'int': 2243} |
| `boxSystemPssKb` | {'int': 2243} |
| `cookiePersistPssKb` | {'int': 2243} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2243} |
| `desktopOtherPssKb` | {'int': 2243} |
| `egressTunnelPssKb` | {'int': 2243} |
| `execDaemonPrimaryPssKb` | {'int': 2243} |
| `execDaemonWindowProcesses` | {'int': 2243} |
| `execDaemonWindowPssKb` | {'int': 2243} |
| `exitWatchPssKb` | {'int': 2243} |
| `kind` | {'str': 2243} |
| `memoryTuning` | {'bool': 2243} |
| `memoryWatchPssKb` | {'int': 2243} |
| `picomPssKb` | {'int': 2243} |
| `playwrightServerPssKb` | {'int': 2243} |
| `playwrightWorkerPssKb` | {'int': 2243} |
| `sandHostPssKb` | {'int': 2243} |
| `sessionSyncPssKb` | {'int': 2243} |
| `storeFusePssKb` | {'int': 2243} |
| `supervisorPssKb` | {'int': 2243} |
| `systemdJournaldPssKb` | {'int': 2243} |
| `systemdOtherPssKb` | {'int': 2243} |
| `trustAnchorsPssKb` | {'int': 2243} |
| `uaGovernorPssKb` | {'int': 2243} |
| `unrecognizedNodeProcesses` | {'int': 2243} |
| `unrecognizedNodePssKb` | {'int': 2243} |
| `unrecognizedOtherPssKb` | {'int': 2243} |
| `webBotAuthPssKb` | {'int': 2243} |
| `websockifyPssKb` | {'int': 2243} |
| `windowRouterPssKb` | {'int': 2243} |
| `x11vncPssKb` | {'int': 2243} |
| `xfcePanelPssKb` | {'int': 2243} |
| `xfwm4PssKb` | {'int': 2243} |
| `xvfbPssKb` | {'int': 2243} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 443} |
| `kind` | {'str': 443} |
| `source` | {'str': 443} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2243 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
