# sandbox_telemetry_parse — 2026-12-30 13:53:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3184988 lines=4521
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2056 |
| `process_role_sample` | 2056 |
| `store_fuse_start` | 401 |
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
| `chromeBrowserPssKb` | {'int': 2056} |
| `chromeGpuPssKb` | {'int': 2056} |
| `chromeOtherPssKb` | {'int': 2056} |
| `chromeProcesses` | {'int': 2056} |
| `chromeProfiles` | {'int': 2056} |
| `chromeRendererMaxPssKb` | {'int': 2056} |
| `chromeRendererPssKb` | {'int': 2056} |
| `chromeRenderers` | {'int': 2056} |
| `chromeTabs` | {'int': 2056} |
| `chromeTabsProbedProfiles` | {'int': 2056} |
| `chromeUtilityPssKb` | {'int': 2056} |
| `desktopPssKb` | {'int': 2056} |
| `hostPssKb` | {'int': 2056} |
| `initMode` | {'str': 2056} |
| `kind` | {'str': 2056} |
| `memAvailableKb` | {'int': 2056} |
| `memTotalKb` | {'int': 2056} |
| `memoryTuning` | {'bool': 2056} |
| `otherPssKb` | {'int': 2056} |
| `processes` | {'int': 2056} |
| `pssFallbackProcesses` | {'int': 2056} |
| `pssShmemKb` | {'int': 2056} |
| `shmemKb` | {'int': 2056} |
| `systemdProcesses` | {'int': 2056} |
| `systemdPssKb` | {'int': 2056} |
| `tmpfsDevShmKb` | {'int': 2056} |
| `tmpfsOtherKb` | {'int': 2056} |
| `tmpfsRunKb` | {'int': 2056} |
| `tmpfsRunUserKb` | {'int': 2056} |
| `tmpfsTailnetKb` | {'int': 2056} |
| `tmpfsTotalUsedKb` | {'int': 2056} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2056} |
| `boundedLogPssKb` | {'int': 2056} |
| `boxNodeOtherPssKb` | {'int': 2056} |
| `boxSystemPssKb` | {'int': 2056} |
| `cookiePersistPssKb` | {'int': 2056} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2056} |
| `desktopOtherPssKb` | {'int': 2056} |
| `egressTunnelPssKb` | {'int': 2056} |
| `execDaemonPrimaryPssKb` | {'int': 2056} |
| `execDaemonWindowProcesses` | {'int': 2056} |
| `execDaemonWindowPssKb` | {'int': 2056} |
| `exitWatchPssKb` | {'int': 2056} |
| `kind` | {'str': 2056} |
| `memoryTuning` | {'bool': 2056} |
| `memoryWatchPssKb` | {'int': 2056} |
| `picomPssKb` | {'int': 2056} |
| `playwrightServerPssKb` | {'int': 2056} |
| `playwrightWorkerPssKb` | {'int': 2056} |
| `sandHostPssKb` | {'int': 2056} |
| `sessionSyncPssKb` | {'int': 2056} |
| `storeFusePssKb` | {'int': 2056} |
| `supervisorPssKb` | {'int': 2056} |
| `systemdJournaldPssKb` | {'int': 2056} |
| `systemdOtherPssKb` | {'int': 2056} |
| `trustAnchorsPssKb` | {'int': 2056} |
| `uaGovernorPssKb` | {'int': 2056} |
| `unrecognizedNodeProcesses` | {'int': 2056} |
| `unrecognizedNodePssKb` | {'int': 2056} |
| `unrecognizedOtherPssKb` | {'int': 2056} |
| `webBotAuthPssKb` | {'int': 2056} |
| `websockifyPssKb` | {'int': 2056} |
| `windowRouterPssKb` | {'int': 2056} |
| `x11vncPssKb` | {'int': 2056} |
| `xfcePanelPssKb` | {'int': 2056} |
| `xfwm4PssKb` | {'int': 2056} |
| `xvfbPssKb` | {'int': 2056} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 401} |
| `kind` | {'str': 401} |
| `source` | {'str': 401} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2056 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
