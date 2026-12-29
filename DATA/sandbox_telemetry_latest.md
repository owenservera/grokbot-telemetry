# sandbox_telemetry_parse — 2026-12-29 17:56:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1848584 lines=2631
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1193 |
| `process_role_sample` | 1193 |
| `store_fuse_start` | 237 |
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
| `chromeBrowserPssKb` | {'int': 1193} |
| `chromeGpuPssKb` | {'int': 1193} |
| `chromeOtherPssKb` | {'int': 1193} |
| `chromeProcesses` | {'int': 1193} |
| `chromeProfiles` | {'int': 1193} |
| `chromeRendererMaxPssKb` | {'int': 1193} |
| `chromeRendererPssKb` | {'int': 1193} |
| `chromeRenderers` | {'int': 1193} |
| `chromeTabs` | {'int': 1193} |
| `chromeTabsProbedProfiles` | {'int': 1193} |
| `chromeUtilityPssKb` | {'int': 1193} |
| `desktopPssKb` | {'int': 1193} |
| `hostPssKb` | {'int': 1193} |
| `initMode` | {'str': 1193} |
| `kind` | {'str': 1193} |
| `memAvailableKb` | {'int': 1193} |
| `memTotalKb` | {'int': 1193} |
| `memoryTuning` | {'bool': 1193} |
| `otherPssKb` | {'int': 1193} |
| `processes` | {'int': 1193} |
| `pssFallbackProcesses` | {'int': 1193} |
| `pssShmemKb` | {'int': 1193} |
| `shmemKb` | {'int': 1193} |
| `systemdProcesses` | {'int': 1193} |
| `systemdPssKb` | {'int': 1193} |
| `tmpfsDevShmKb` | {'int': 1193} |
| `tmpfsOtherKb` | {'int': 1193} |
| `tmpfsRunKb` | {'int': 1193} |
| `tmpfsRunUserKb` | {'int': 1193} |
| `tmpfsTailnetKb` | {'int': 1193} |
| `tmpfsTotalUsedKb` | {'int': 1193} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1193} |
| `boundedLogPssKb` | {'int': 1193} |
| `boxNodeOtherPssKb` | {'int': 1193} |
| `boxSystemPssKb` | {'int': 1193} |
| `cookiePersistPssKb` | {'int': 1193} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1193} |
| `desktopOtherPssKb` | {'int': 1193} |
| `egressTunnelPssKb` | {'int': 1193} |
| `execDaemonPrimaryPssKb` | {'int': 1193} |
| `execDaemonWindowProcesses` | {'int': 1193} |
| `execDaemonWindowPssKb` | {'int': 1193} |
| `exitWatchPssKb` | {'int': 1193} |
| `kind` | {'str': 1193} |
| `memoryTuning` | {'bool': 1193} |
| `memoryWatchPssKb` | {'int': 1193} |
| `picomPssKb` | {'int': 1193} |
| `playwrightServerPssKb` | {'int': 1193} |
| `playwrightWorkerPssKb` | {'int': 1193} |
| `sandHostPssKb` | {'int': 1193} |
| `sessionSyncPssKb` | {'int': 1193} |
| `storeFusePssKb` | {'int': 1193} |
| `supervisorPssKb` | {'int': 1193} |
| `systemdJournaldPssKb` | {'int': 1193} |
| `systemdOtherPssKb` | {'int': 1193} |
| `trustAnchorsPssKb` | {'int': 1193} |
| `uaGovernorPssKb` | {'int': 1193} |
| `unrecognizedNodeProcesses` | {'int': 1193} |
| `unrecognizedNodePssKb` | {'int': 1193} |
| `unrecognizedOtherPssKb` | {'int': 1193} |
| `webBotAuthPssKb` | {'int': 1193} |
| `websockifyPssKb` | {'int': 1193} |
| `windowRouterPssKb` | {'int': 1193} |
| `x11vncPssKb` | {'int': 1193} |
| `xfcePanelPssKb` | {'int': 1193} |
| `xfwm4PssKb` | {'int': 1193} |
| `xvfbPssKb` | {'int': 1193} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 237} |
| `kind` | {'str': 237} |
| `source` | {'str': 237} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1193 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
