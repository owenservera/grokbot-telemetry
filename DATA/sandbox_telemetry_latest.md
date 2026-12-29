# sandbox_telemetry_parse — 2026-12-29 15:49:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1689740 lines=2414
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1090 |
| `process_role_sample` | 1090 |
| `store_fuse_start` | 226 |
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
| `chromeBrowserPssKb` | {'int': 1090} |
| `chromeGpuPssKb` | {'int': 1090} |
| `chromeOtherPssKb` | {'int': 1090} |
| `chromeProcesses` | {'int': 1090} |
| `chromeProfiles` | {'int': 1090} |
| `chromeRendererMaxPssKb` | {'int': 1090} |
| `chromeRendererPssKb` | {'int': 1090} |
| `chromeRenderers` | {'int': 1090} |
| `chromeTabs` | {'int': 1090} |
| `chromeTabsProbedProfiles` | {'int': 1090} |
| `chromeUtilityPssKb` | {'int': 1090} |
| `desktopPssKb` | {'int': 1090} |
| `hostPssKb` | {'int': 1090} |
| `initMode` | {'str': 1090} |
| `kind` | {'str': 1090} |
| `memAvailableKb` | {'int': 1090} |
| `memTotalKb` | {'int': 1090} |
| `memoryTuning` | {'bool': 1090} |
| `otherPssKb` | {'int': 1090} |
| `processes` | {'int': 1090} |
| `pssFallbackProcesses` | {'int': 1090} |
| `pssShmemKb` | {'int': 1090} |
| `shmemKb` | {'int': 1090} |
| `systemdProcesses` | {'int': 1090} |
| `systemdPssKb` | {'int': 1090} |
| `tmpfsDevShmKb` | {'int': 1090} |
| `tmpfsOtherKb` | {'int': 1090} |
| `tmpfsRunKb` | {'int': 1090} |
| `tmpfsRunUserKb` | {'int': 1090} |
| `tmpfsTailnetKb` | {'int': 1090} |
| `tmpfsTotalUsedKb` | {'int': 1090} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1090} |
| `boundedLogPssKb` | {'int': 1090} |
| `boxNodeOtherPssKb` | {'int': 1090} |
| `boxSystemPssKb` | {'int': 1090} |
| `cookiePersistPssKb` | {'int': 1090} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1090} |
| `desktopOtherPssKb` | {'int': 1090} |
| `egressTunnelPssKb` | {'int': 1090} |
| `execDaemonPrimaryPssKb` | {'int': 1090} |
| `execDaemonWindowProcesses` | {'int': 1090} |
| `execDaemonWindowPssKb` | {'int': 1090} |
| `exitWatchPssKb` | {'int': 1090} |
| `kind` | {'str': 1090} |
| `memoryTuning` | {'bool': 1090} |
| `memoryWatchPssKb` | {'int': 1090} |
| `picomPssKb` | {'int': 1090} |
| `playwrightServerPssKb` | {'int': 1090} |
| `playwrightWorkerPssKb` | {'int': 1090} |
| `sandHostPssKb` | {'int': 1090} |
| `sessionSyncPssKb` | {'int': 1090} |
| `storeFusePssKb` | {'int': 1090} |
| `supervisorPssKb` | {'int': 1090} |
| `systemdJournaldPssKb` | {'int': 1090} |
| `systemdOtherPssKb` | {'int': 1090} |
| `trustAnchorsPssKb` | {'int': 1090} |
| `uaGovernorPssKb` | {'int': 1090} |
| `unrecognizedNodeProcesses` | {'int': 1090} |
| `unrecognizedNodePssKb` | {'int': 1090} |
| `unrecognizedOtherPssKb` | {'int': 1090} |
| `webBotAuthPssKb` | {'int': 1090} |
| `websockifyPssKb` | {'int': 1090} |
| `windowRouterPssKb` | {'int': 1090} |
| `x11vncPssKb` | {'int': 1090} |
| `xfcePanelPssKb` | {'int': 1090} |
| `xfwm4PssKb` | {'int': 1090} |
| `xvfbPssKb` | {'int': 1090} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 226} |
| `kind` | {'str': 226} |
| `source` | {'str': 226} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1090 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
