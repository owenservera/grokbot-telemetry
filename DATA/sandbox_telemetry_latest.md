# sandbox_telemetry_parse — 2026-12-29 20:24:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2020433 lines=2873
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1304 |
| `process_role_sample` | 1304 |
| `store_fuse_start` | 257 |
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
| `chromeBrowserPssKb` | {'int': 1304} |
| `chromeGpuPssKb` | {'int': 1304} |
| `chromeOtherPssKb` | {'int': 1304} |
| `chromeProcesses` | {'int': 1304} |
| `chromeProfiles` | {'int': 1304} |
| `chromeRendererMaxPssKb` | {'int': 1304} |
| `chromeRendererPssKb` | {'int': 1304} |
| `chromeRenderers` | {'int': 1304} |
| `chromeTabs` | {'int': 1304} |
| `chromeTabsProbedProfiles` | {'int': 1304} |
| `chromeUtilityPssKb` | {'int': 1304} |
| `desktopPssKb` | {'int': 1304} |
| `hostPssKb` | {'int': 1304} |
| `initMode` | {'str': 1304} |
| `kind` | {'str': 1304} |
| `memAvailableKb` | {'int': 1304} |
| `memTotalKb` | {'int': 1304} |
| `memoryTuning` | {'bool': 1304} |
| `otherPssKb` | {'int': 1304} |
| `processes` | {'int': 1304} |
| `pssFallbackProcesses` | {'int': 1304} |
| `pssShmemKb` | {'int': 1304} |
| `shmemKb` | {'int': 1304} |
| `systemdProcesses` | {'int': 1304} |
| `systemdPssKb` | {'int': 1304} |
| `tmpfsDevShmKb` | {'int': 1304} |
| `tmpfsOtherKb` | {'int': 1304} |
| `tmpfsRunKb` | {'int': 1304} |
| `tmpfsRunUserKb` | {'int': 1304} |
| `tmpfsTailnetKb` | {'int': 1304} |
| `tmpfsTotalUsedKb` | {'int': 1304} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1304} |
| `boundedLogPssKb` | {'int': 1304} |
| `boxNodeOtherPssKb` | {'int': 1304} |
| `boxSystemPssKb` | {'int': 1304} |
| `cookiePersistPssKb` | {'int': 1304} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1304} |
| `desktopOtherPssKb` | {'int': 1304} |
| `egressTunnelPssKb` | {'int': 1304} |
| `execDaemonPrimaryPssKb` | {'int': 1304} |
| `execDaemonWindowProcesses` | {'int': 1304} |
| `execDaemonWindowPssKb` | {'int': 1304} |
| `exitWatchPssKb` | {'int': 1304} |
| `kind` | {'str': 1304} |
| `memoryTuning` | {'bool': 1304} |
| `memoryWatchPssKb` | {'int': 1304} |
| `picomPssKb` | {'int': 1304} |
| `playwrightServerPssKb` | {'int': 1304} |
| `playwrightWorkerPssKb` | {'int': 1304} |
| `sandHostPssKb` | {'int': 1304} |
| `sessionSyncPssKb` | {'int': 1304} |
| `storeFusePssKb` | {'int': 1304} |
| `supervisorPssKb` | {'int': 1304} |
| `systemdJournaldPssKb` | {'int': 1304} |
| `systemdOtherPssKb` | {'int': 1304} |
| `trustAnchorsPssKb` | {'int': 1304} |
| `uaGovernorPssKb` | {'int': 1304} |
| `unrecognizedNodeProcesses` | {'int': 1304} |
| `unrecognizedNodePssKb` | {'int': 1304} |
| `unrecognizedOtherPssKb` | {'int': 1304} |
| `webBotAuthPssKb` | {'int': 1304} |
| `websockifyPssKb` | {'int': 1304} |
| `windowRouterPssKb` | {'int': 1304} |
| `x11vncPssKb` | {'int': 1304} |
| `xfcePanelPssKb` | {'int': 1304} |
| `xfwm4PssKb` | {'int': 1304} |
| `xvfbPssKb` | {'int': 1304} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 257} |
| `kind` | {'str': 257} |
| `source` | {'str': 257} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1304 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
