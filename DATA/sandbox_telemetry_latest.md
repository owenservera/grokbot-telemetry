# sandbox_telemetry_parse — 2026-12-29 14:58:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1637023 lines=2338
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1056 |
| `process_role_sample` | 1056 |
| `store_fuse_start` | 218 |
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
| `chromeBrowserPssKb` | {'int': 1056} |
| `chromeGpuPssKb` | {'int': 1056} |
| `chromeOtherPssKb` | {'int': 1056} |
| `chromeProcesses` | {'int': 1056} |
| `chromeProfiles` | {'int': 1056} |
| `chromeRendererMaxPssKb` | {'int': 1056} |
| `chromeRendererPssKb` | {'int': 1056} |
| `chromeRenderers` | {'int': 1056} |
| `chromeTabs` | {'int': 1056} |
| `chromeTabsProbedProfiles` | {'int': 1056} |
| `chromeUtilityPssKb` | {'int': 1056} |
| `desktopPssKb` | {'int': 1056} |
| `hostPssKb` | {'int': 1056} |
| `initMode` | {'str': 1056} |
| `kind` | {'str': 1056} |
| `memAvailableKb` | {'int': 1056} |
| `memTotalKb` | {'int': 1056} |
| `memoryTuning` | {'bool': 1056} |
| `otherPssKb` | {'int': 1056} |
| `processes` | {'int': 1056} |
| `pssFallbackProcesses` | {'int': 1056} |
| `pssShmemKb` | {'int': 1056} |
| `shmemKb` | {'int': 1056} |
| `systemdProcesses` | {'int': 1056} |
| `systemdPssKb` | {'int': 1056} |
| `tmpfsDevShmKb` | {'int': 1056} |
| `tmpfsOtherKb` | {'int': 1056} |
| `tmpfsRunKb` | {'int': 1056} |
| `tmpfsRunUserKb` | {'int': 1056} |
| `tmpfsTailnetKb` | {'int': 1056} |
| `tmpfsTotalUsedKb` | {'int': 1056} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1056} |
| `boundedLogPssKb` | {'int': 1056} |
| `boxNodeOtherPssKb` | {'int': 1056} |
| `boxSystemPssKb` | {'int': 1056} |
| `cookiePersistPssKb` | {'int': 1056} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1056} |
| `desktopOtherPssKb` | {'int': 1056} |
| `egressTunnelPssKb` | {'int': 1056} |
| `execDaemonPrimaryPssKb` | {'int': 1056} |
| `execDaemonWindowProcesses` | {'int': 1056} |
| `execDaemonWindowPssKb` | {'int': 1056} |
| `exitWatchPssKb` | {'int': 1056} |
| `kind` | {'str': 1056} |
| `memoryTuning` | {'bool': 1056} |
| `memoryWatchPssKb` | {'int': 1056} |
| `picomPssKb` | {'int': 1056} |
| `playwrightServerPssKb` | {'int': 1056} |
| `playwrightWorkerPssKb` | {'int': 1056} |
| `sandHostPssKb` | {'int': 1056} |
| `sessionSyncPssKb` | {'int': 1056} |
| `storeFusePssKb` | {'int': 1056} |
| `supervisorPssKb` | {'int': 1056} |
| `systemdJournaldPssKb` | {'int': 1056} |
| `systemdOtherPssKb` | {'int': 1056} |
| `trustAnchorsPssKb` | {'int': 1056} |
| `uaGovernorPssKb` | {'int': 1056} |
| `unrecognizedNodeProcesses` | {'int': 1056} |
| `unrecognizedNodePssKb` | {'int': 1056} |
| `unrecognizedOtherPssKb` | {'int': 1056} |
| `webBotAuthPssKb` | {'int': 1056} |
| `websockifyPssKb` | {'int': 1056} |
| `windowRouterPssKb` | {'int': 1056} |
| `x11vncPssKb` | {'int': 1056} |
| `xfcePanelPssKb` | {'int': 1056} |
| `xfwm4PssKb` | {'int': 1056} |
| `xvfbPssKb` | {'int': 1056} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 218} |
| `kind` | {'str': 218} |
| `source` | {'str': 218} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1056 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
