# sandbox_telemetry_parse — 2026-12-31 09:50:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4472216 lines=6365
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2886 |
| `process_role_sample` | 2886 |
| `store_fuse_start` | 581 |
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
| `chromeBrowserPssKb` | {'int': 2886} |
| `chromeGpuPssKb` | {'int': 2886} |
| `chromeOtherPssKb` | {'int': 2886} |
| `chromeProcesses` | {'int': 2886} |
| `chromeProfiles` | {'int': 2886} |
| `chromeRendererMaxPssKb` | {'int': 2886} |
| `chromeRendererPssKb` | {'int': 2886} |
| `chromeRenderers` | {'int': 2886} |
| `chromeTabs` | {'int': 2886} |
| `chromeTabsProbedProfiles` | {'int': 2886} |
| `chromeUtilityPssKb` | {'int': 2886} |
| `desktopPssKb` | {'int': 2886} |
| `hostPssKb` | {'int': 2886} |
| `initMode` | {'str': 2886} |
| `kind` | {'str': 2886} |
| `memAvailableKb` | {'int': 2886} |
| `memTotalKb` | {'int': 2886} |
| `memoryTuning` | {'bool': 2886} |
| `otherPssKb` | {'int': 2886} |
| `processes` | {'int': 2886} |
| `pssFallbackProcesses` | {'int': 2886} |
| `pssShmemKb` | {'int': 2886} |
| `shmemKb` | {'int': 2886} |
| `systemdProcesses` | {'int': 2886} |
| `systemdPssKb` | {'int': 2886} |
| `tmpfsDevShmKb` | {'int': 2886} |
| `tmpfsOtherKb` | {'int': 2886} |
| `tmpfsRunKb` | {'int': 2886} |
| `tmpfsRunUserKb` | {'int': 2886} |
| `tmpfsTailnetKb` | {'int': 2886} |
| `tmpfsTotalUsedKb` | {'int': 2886} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2886} |
| `boundedLogPssKb` | {'int': 2886} |
| `boxNodeOtherPssKb` | {'int': 2886} |
| `boxSystemPssKb` | {'int': 2886} |
| `cookiePersistPssKb` | {'int': 2886} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2886} |
| `desktopOtherPssKb` | {'int': 2886} |
| `egressTunnelPssKb` | {'int': 2886} |
| `execDaemonPrimaryPssKb` | {'int': 2886} |
| `execDaemonWindowProcesses` | {'int': 2886} |
| `execDaemonWindowPssKb` | {'int': 2886} |
| `exitWatchPssKb` | {'int': 2886} |
| `kind` | {'str': 2886} |
| `memoryTuning` | {'bool': 2886} |
| `memoryWatchPssKb` | {'int': 2886} |
| `picomPssKb` | {'int': 2886} |
| `playwrightServerPssKb` | {'int': 2886} |
| `playwrightWorkerPssKb` | {'int': 2886} |
| `sandHostPssKb` | {'int': 2886} |
| `sessionSyncPssKb` | {'int': 2886} |
| `storeFusePssKb` | {'int': 2886} |
| `supervisorPssKb` | {'int': 2886} |
| `systemdJournaldPssKb` | {'int': 2886} |
| `systemdOtherPssKb` | {'int': 2886} |
| `trustAnchorsPssKb` | {'int': 2886} |
| `uaGovernorPssKb` | {'int': 2886} |
| `unrecognizedNodeProcesses` | {'int': 2886} |
| `unrecognizedNodePssKb` | {'int': 2886} |
| `unrecognizedOtherPssKb` | {'int': 2886} |
| `webBotAuthPssKb` | {'int': 2886} |
| `websockifyPssKb` | {'int': 2886} |
| `windowRouterPssKb` | {'int': 2886} |
| `x11vncPssKb` | {'int': 2886} |
| `xfcePanelPssKb` | {'int': 2886} |
| `xfwm4PssKb` | {'int': 2886} |
| `xvfbPssKb` | {'int': 2886} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 581} |
| `kind` | {'str': 581} |
| `source` | {'str': 581} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2886 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
