# sandbox_telemetry_parse — 2026-12-28 21:33:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=485837 lines=701
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 313 |
| `process_role_sample` | 313 |
| `store_fuse_start` | 67 |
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
| `chromeBrowserPssKb` | {'int': 313} |
| `chromeGpuPssKb` | {'int': 313} |
| `chromeOtherPssKb` | {'int': 313} |
| `chromeProcesses` | {'int': 313} |
| `chromeProfiles` | {'int': 313} |
| `chromeRendererMaxPssKb` | {'int': 313} |
| `chromeRendererPssKb` | {'int': 313} |
| `chromeRenderers` | {'int': 313} |
| `chromeTabs` | {'int': 313} |
| `chromeTabsProbedProfiles` | {'int': 313} |
| `chromeUtilityPssKb` | {'int': 313} |
| `desktopPssKb` | {'int': 313} |
| `hostPssKb` | {'int': 313} |
| `initMode` | {'str': 313} |
| `kind` | {'str': 313} |
| `memAvailableKb` | {'int': 313} |
| `memTotalKb` | {'int': 313} |
| `memoryTuning` | {'bool': 313} |
| `otherPssKb` | {'int': 313} |
| `processes` | {'int': 313} |
| `pssFallbackProcesses` | {'int': 313} |
| `pssShmemKb` | {'int': 313} |
| `shmemKb` | {'int': 313} |
| `systemdProcesses` | {'int': 313} |
| `systemdPssKb` | {'int': 313} |
| `tmpfsDevShmKb` | {'int': 313} |
| `tmpfsOtherKb` | {'int': 313} |
| `tmpfsRunKb` | {'int': 313} |
| `tmpfsRunUserKb` | {'int': 313} |
| `tmpfsTailnetKb` | {'int': 313} |
| `tmpfsTotalUsedKb` | {'int': 313} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 313} |
| `boundedLogPssKb` | {'int': 313} |
| `boxNodeOtherPssKb` | {'int': 313} |
| `boxSystemPssKb` | {'int': 313} |
| `cookiePersistPssKb` | {'int': 313} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 313} |
| `desktopOtherPssKb` | {'int': 313} |
| `egressTunnelPssKb` | {'int': 313} |
| `execDaemonPrimaryPssKb` | {'int': 313} |
| `execDaemonWindowProcesses` | {'int': 313} |
| `execDaemonWindowPssKb` | {'int': 313} |
| `exitWatchPssKb` | {'int': 313} |
| `kind` | {'str': 313} |
| `memoryTuning` | {'bool': 313} |
| `memoryWatchPssKb` | {'int': 313} |
| `picomPssKb` | {'int': 313} |
| `playwrightServerPssKb` | {'int': 313} |
| `playwrightWorkerPssKb` | {'int': 313} |
| `sandHostPssKb` | {'int': 313} |
| `sessionSyncPssKb` | {'int': 313} |
| `storeFusePssKb` | {'int': 313} |
| `supervisorPssKb` | {'int': 313} |
| `systemdJournaldPssKb` | {'int': 313} |
| `systemdOtherPssKb` | {'int': 313} |
| `trustAnchorsPssKb` | {'int': 313} |
| `uaGovernorPssKb` | {'int': 313} |
| `unrecognizedNodeProcesses` | {'int': 313} |
| `unrecognizedNodePssKb` | {'int': 313} |
| `unrecognizedOtherPssKb` | {'int': 313} |
| `webBotAuthPssKb` | {'int': 313} |
| `websockifyPssKb` | {'int': 313} |
| `windowRouterPssKb` | {'int': 313} |
| `x11vncPssKb` | {'int': 313} |
| `xfcePanelPssKb` | {'int': 313} |
| `xfwm4PssKb` | {'int': 313} |
| `xvfbPssKb` | {'int': 313} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 67} |
| `kind` | {'str': 67} |
| `source` | {'str': 67} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=313 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
