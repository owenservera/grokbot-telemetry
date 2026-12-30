# sandbox_telemetry_parse — 2026-12-30 15:34:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3296470 lines=4678
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2128 |
| `process_role_sample` | 2128 |
| `store_fuse_start` | 414 |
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
| `chromeBrowserPssKb` | {'int': 2128} |
| `chromeGpuPssKb` | {'int': 2128} |
| `chromeOtherPssKb` | {'int': 2128} |
| `chromeProcesses` | {'int': 2128} |
| `chromeProfiles` | {'int': 2128} |
| `chromeRendererMaxPssKb` | {'int': 2128} |
| `chromeRendererPssKb` | {'int': 2128} |
| `chromeRenderers` | {'int': 2128} |
| `chromeTabs` | {'int': 2128} |
| `chromeTabsProbedProfiles` | {'int': 2128} |
| `chromeUtilityPssKb` | {'int': 2128} |
| `desktopPssKb` | {'int': 2128} |
| `hostPssKb` | {'int': 2128} |
| `initMode` | {'str': 2128} |
| `kind` | {'str': 2128} |
| `memAvailableKb` | {'int': 2128} |
| `memTotalKb` | {'int': 2128} |
| `memoryTuning` | {'bool': 2128} |
| `otherPssKb` | {'int': 2128} |
| `processes` | {'int': 2128} |
| `pssFallbackProcesses` | {'int': 2128} |
| `pssShmemKb` | {'int': 2128} |
| `shmemKb` | {'int': 2128} |
| `systemdProcesses` | {'int': 2128} |
| `systemdPssKb` | {'int': 2128} |
| `tmpfsDevShmKb` | {'int': 2128} |
| `tmpfsOtherKb` | {'int': 2128} |
| `tmpfsRunKb` | {'int': 2128} |
| `tmpfsRunUserKb` | {'int': 2128} |
| `tmpfsTailnetKb` | {'int': 2128} |
| `tmpfsTotalUsedKb` | {'int': 2128} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2128} |
| `boundedLogPssKb` | {'int': 2128} |
| `boxNodeOtherPssKb` | {'int': 2128} |
| `boxSystemPssKb` | {'int': 2128} |
| `cookiePersistPssKb` | {'int': 2128} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2128} |
| `desktopOtherPssKb` | {'int': 2128} |
| `egressTunnelPssKb` | {'int': 2128} |
| `execDaemonPrimaryPssKb` | {'int': 2128} |
| `execDaemonWindowProcesses` | {'int': 2128} |
| `execDaemonWindowPssKb` | {'int': 2128} |
| `exitWatchPssKb` | {'int': 2128} |
| `kind` | {'str': 2128} |
| `memoryTuning` | {'bool': 2128} |
| `memoryWatchPssKb` | {'int': 2128} |
| `picomPssKb` | {'int': 2128} |
| `playwrightServerPssKb` | {'int': 2128} |
| `playwrightWorkerPssKb` | {'int': 2128} |
| `sandHostPssKb` | {'int': 2128} |
| `sessionSyncPssKb` | {'int': 2128} |
| `storeFusePssKb` | {'int': 2128} |
| `supervisorPssKb` | {'int': 2128} |
| `systemdJournaldPssKb` | {'int': 2128} |
| `systemdOtherPssKb` | {'int': 2128} |
| `trustAnchorsPssKb` | {'int': 2128} |
| `uaGovernorPssKb` | {'int': 2128} |
| `unrecognizedNodeProcesses` | {'int': 2128} |
| `unrecognizedNodePssKb` | {'int': 2128} |
| `unrecognizedOtherPssKb` | {'int': 2128} |
| `webBotAuthPssKb` | {'int': 2128} |
| `websockifyPssKb` | {'int': 2128} |
| `windowRouterPssKb` | {'int': 2128} |
| `x11vncPssKb` | {'int': 2128} |
| `xfcePanelPssKb` | {'int': 2128} |
| `xfwm4PssKb` | {'int': 2128} |
| `xvfbPssKb` | {'int': 2128} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 414} |
| `kind` | {'str': 414} |
| `source` | {'str': 414} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2128 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
