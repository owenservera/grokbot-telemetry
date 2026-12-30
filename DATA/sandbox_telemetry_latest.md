# sandbox_telemetry_parse — 2026-12-30 18:59:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3507587 lines=4984
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2264 |
| `process_role_sample` | 2264 |
| `store_fuse_start` | 448 |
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
| `chromeBrowserPssKb` | {'int': 2264} |
| `chromeGpuPssKb` | {'int': 2264} |
| `chromeOtherPssKb` | {'int': 2264} |
| `chromeProcesses` | {'int': 2264} |
| `chromeProfiles` | {'int': 2264} |
| `chromeRendererMaxPssKb` | {'int': 2264} |
| `chromeRendererPssKb` | {'int': 2264} |
| `chromeRenderers` | {'int': 2264} |
| `chromeTabs` | {'int': 2264} |
| `chromeTabsProbedProfiles` | {'int': 2264} |
| `chromeUtilityPssKb` | {'int': 2264} |
| `desktopPssKb` | {'int': 2264} |
| `hostPssKb` | {'int': 2264} |
| `initMode` | {'str': 2264} |
| `kind` | {'str': 2264} |
| `memAvailableKb` | {'int': 2264} |
| `memTotalKb` | {'int': 2264} |
| `memoryTuning` | {'bool': 2264} |
| `otherPssKb` | {'int': 2264} |
| `processes` | {'int': 2264} |
| `pssFallbackProcesses` | {'int': 2264} |
| `pssShmemKb` | {'int': 2264} |
| `shmemKb` | {'int': 2264} |
| `systemdProcesses` | {'int': 2264} |
| `systemdPssKb` | {'int': 2264} |
| `tmpfsDevShmKb` | {'int': 2264} |
| `tmpfsOtherKb` | {'int': 2264} |
| `tmpfsRunKb` | {'int': 2264} |
| `tmpfsRunUserKb` | {'int': 2264} |
| `tmpfsTailnetKb` | {'int': 2264} |
| `tmpfsTotalUsedKb` | {'int': 2264} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2264} |
| `boundedLogPssKb` | {'int': 2264} |
| `boxNodeOtherPssKb` | {'int': 2264} |
| `boxSystemPssKb` | {'int': 2264} |
| `cookiePersistPssKb` | {'int': 2264} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2264} |
| `desktopOtherPssKb` | {'int': 2264} |
| `egressTunnelPssKb` | {'int': 2264} |
| `execDaemonPrimaryPssKb` | {'int': 2264} |
| `execDaemonWindowProcesses` | {'int': 2264} |
| `execDaemonWindowPssKb` | {'int': 2264} |
| `exitWatchPssKb` | {'int': 2264} |
| `kind` | {'str': 2264} |
| `memoryTuning` | {'bool': 2264} |
| `memoryWatchPssKb` | {'int': 2264} |
| `picomPssKb` | {'int': 2264} |
| `playwrightServerPssKb` | {'int': 2264} |
| `playwrightWorkerPssKb` | {'int': 2264} |
| `sandHostPssKb` | {'int': 2264} |
| `sessionSyncPssKb` | {'int': 2264} |
| `storeFusePssKb` | {'int': 2264} |
| `supervisorPssKb` | {'int': 2264} |
| `systemdJournaldPssKb` | {'int': 2264} |
| `systemdOtherPssKb` | {'int': 2264} |
| `trustAnchorsPssKb` | {'int': 2264} |
| `uaGovernorPssKb` | {'int': 2264} |
| `unrecognizedNodeProcesses` | {'int': 2264} |
| `unrecognizedNodePssKb` | {'int': 2264} |
| `unrecognizedOtherPssKb` | {'int': 2264} |
| `webBotAuthPssKb` | {'int': 2264} |
| `websockifyPssKb` | {'int': 2264} |
| `windowRouterPssKb` | {'int': 2264} |
| `x11vncPssKb` | {'int': 2264} |
| `xfcePanelPssKb` | {'int': 2264} |
| `xfwm4PssKb` | {'int': 2264} |
| `xvfbPssKb` | {'int': 2264} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 448} |
| `kind` | {'str': 448} |
| `source` | {'str': 448} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2264 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
