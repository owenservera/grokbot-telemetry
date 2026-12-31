# sandbox_telemetry_parse — 2026-12-31 23:20:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5330680 lines=7606
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3439 |
| `process_role_sample` | 3439 |
| `store_fuse_start` | 716 |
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
| `chromeBrowserPssKb` | {'int': 3439} |
| `chromeGpuPssKb` | {'int': 3439} |
| `chromeOtherPssKb` | {'int': 3439} |
| `chromeProcesses` | {'int': 3439} |
| `chromeProfiles` | {'int': 3439} |
| `chromeRendererMaxPssKb` | {'int': 3439} |
| `chromeRendererPssKb` | {'int': 3439} |
| `chromeRenderers` | {'int': 3439} |
| `chromeTabs` | {'int': 3439} |
| `chromeTabsProbedProfiles` | {'int': 3439} |
| `chromeUtilityPssKb` | {'int': 3439} |
| `desktopPssKb` | {'int': 3439} |
| `hostPssKb` | {'int': 3439} |
| `initMode` | {'str': 3439} |
| `kind` | {'str': 3439} |
| `memAvailableKb` | {'int': 3439} |
| `memTotalKb` | {'int': 3439} |
| `memoryTuning` | {'bool': 3439} |
| `otherPssKb` | {'int': 3439} |
| `processes` | {'int': 3439} |
| `pssFallbackProcesses` | {'int': 3439} |
| `pssShmemKb` | {'int': 3439} |
| `shmemKb` | {'int': 3439} |
| `systemdProcesses` | {'int': 3439} |
| `systemdPssKb` | {'int': 3439} |
| `tmpfsDevShmKb` | {'int': 3439} |
| `tmpfsOtherKb` | {'int': 3439} |
| `tmpfsRunKb` | {'int': 3439} |
| `tmpfsRunUserKb` | {'int': 3439} |
| `tmpfsTailnetKb` | {'int': 3439} |
| `tmpfsTotalUsedKb` | {'int': 3439} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3439} |
| `boundedLogPssKb` | {'int': 3439} |
| `boxNodeOtherPssKb` | {'int': 3439} |
| `boxSystemPssKb` | {'int': 3439} |
| `cookiePersistPssKb` | {'int': 3439} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3439} |
| `desktopOtherPssKb` | {'int': 3439} |
| `egressTunnelPssKb` | {'int': 3439} |
| `execDaemonPrimaryPssKb` | {'int': 3439} |
| `execDaemonWindowProcesses` | {'int': 3439} |
| `execDaemonWindowPssKb` | {'int': 3439} |
| `exitWatchPssKb` | {'int': 3439} |
| `kind` | {'str': 3439} |
| `memoryTuning` | {'bool': 3439} |
| `memoryWatchPssKb` | {'int': 3439} |
| `picomPssKb` | {'int': 3439} |
| `playwrightServerPssKb` | {'int': 3439} |
| `playwrightWorkerPssKb` | {'int': 3439} |
| `sandHostPssKb` | {'int': 3439} |
| `sessionSyncPssKb` | {'int': 3439} |
| `storeFusePssKb` | {'int': 3439} |
| `supervisorPssKb` | {'int': 3439} |
| `systemdJournaldPssKb` | {'int': 3439} |
| `systemdOtherPssKb` | {'int': 3439} |
| `trustAnchorsPssKb` | {'int': 3439} |
| `uaGovernorPssKb` | {'int': 3439} |
| `unrecognizedNodeProcesses` | {'int': 3439} |
| `unrecognizedNodePssKb` | {'int': 3439} |
| `unrecognizedOtherPssKb` | {'int': 3439} |
| `webBotAuthPssKb` | {'int': 3439} |
| `websockifyPssKb` | {'int': 3439} |
| `windowRouterPssKb` | {'int': 3439} |
| `x11vncPssKb` | {'int': 3439} |
| `xfcePanelPssKb` | {'int': 3439} |
| `xfwm4PssKb` | {'int': 3439} |
| `xvfbPssKb` | {'int': 3439} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 716} |
| `kind` | {'str': 716} |
| `source` | {'str': 716} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3439 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
