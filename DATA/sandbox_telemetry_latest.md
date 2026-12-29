# sandbox_telemetry_parse — 2026-12-29 18:31:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1884403 lines=2684
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1216 |
| `process_role_sample` | 1216 |
| `store_fuse_start` | 244 |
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
| `chromeBrowserPssKb` | {'int': 1216} |
| `chromeGpuPssKb` | {'int': 1216} |
| `chromeOtherPssKb` | {'int': 1216} |
| `chromeProcesses` | {'int': 1216} |
| `chromeProfiles` | {'int': 1216} |
| `chromeRendererMaxPssKb` | {'int': 1216} |
| `chromeRendererPssKb` | {'int': 1216} |
| `chromeRenderers` | {'int': 1216} |
| `chromeTabs` | {'int': 1216} |
| `chromeTabsProbedProfiles` | {'int': 1216} |
| `chromeUtilityPssKb` | {'int': 1216} |
| `desktopPssKb` | {'int': 1216} |
| `hostPssKb` | {'int': 1216} |
| `initMode` | {'str': 1216} |
| `kind` | {'str': 1216} |
| `memAvailableKb` | {'int': 1216} |
| `memTotalKb` | {'int': 1216} |
| `memoryTuning` | {'bool': 1216} |
| `otherPssKb` | {'int': 1216} |
| `processes` | {'int': 1216} |
| `pssFallbackProcesses` | {'int': 1216} |
| `pssShmemKb` | {'int': 1216} |
| `shmemKb` | {'int': 1216} |
| `systemdProcesses` | {'int': 1216} |
| `systemdPssKb` | {'int': 1216} |
| `tmpfsDevShmKb` | {'int': 1216} |
| `tmpfsOtherKb` | {'int': 1216} |
| `tmpfsRunKb` | {'int': 1216} |
| `tmpfsRunUserKb` | {'int': 1216} |
| `tmpfsTailnetKb` | {'int': 1216} |
| `tmpfsTotalUsedKb` | {'int': 1216} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1216} |
| `boundedLogPssKb` | {'int': 1216} |
| `boxNodeOtherPssKb` | {'int': 1216} |
| `boxSystemPssKb` | {'int': 1216} |
| `cookiePersistPssKb` | {'int': 1216} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1216} |
| `desktopOtherPssKb` | {'int': 1216} |
| `egressTunnelPssKb` | {'int': 1216} |
| `execDaemonPrimaryPssKb` | {'int': 1216} |
| `execDaemonWindowProcesses` | {'int': 1216} |
| `execDaemonWindowPssKb` | {'int': 1216} |
| `exitWatchPssKb` | {'int': 1216} |
| `kind` | {'str': 1216} |
| `memoryTuning` | {'bool': 1216} |
| `memoryWatchPssKb` | {'int': 1216} |
| `picomPssKb` | {'int': 1216} |
| `playwrightServerPssKb` | {'int': 1216} |
| `playwrightWorkerPssKb` | {'int': 1216} |
| `sandHostPssKb` | {'int': 1216} |
| `sessionSyncPssKb` | {'int': 1216} |
| `storeFusePssKb` | {'int': 1216} |
| `supervisorPssKb` | {'int': 1216} |
| `systemdJournaldPssKb` | {'int': 1216} |
| `systemdOtherPssKb` | {'int': 1216} |
| `trustAnchorsPssKb` | {'int': 1216} |
| `uaGovernorPssKb` | {'int': 1216} |
| `unrecognizedNodeProcesses` | {'int': 1216} |
| `unrecognizedNodePssKb` | {'int': 1216} |
| `unrecognizedOtherPssKb` | {'int': 1216} |
| `webBotAuthPssKb` | {'int': 1216} |
| `websockifyPssKb` | {'int': 1216} |
| `windowRouterPssKb` | {'int': 1216} |
| `x11vncPssKb` | {'int': 1216} |
| `xfcePanelPssKb` | {'int': 1216} |
| `xfwm4PssKb` | {'int': 1216} |
| `xvfbPssKb` | {'int': 1216} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 244} |
| `kind` | {'str': 244} |
| `source` | {'str': 244} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1216 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
