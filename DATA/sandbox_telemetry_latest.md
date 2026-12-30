# sandbox_telemetry_parse — 2026-12-30 08:04:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2811234 lines=3986
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1815 |
| `process_role_sample` | 1815 |
| `store_fuse_start` | 348 |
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
| `chromeBrowserPssKb` | {'int': 1815} |
| `chromeGpuPssKb` | {'int': 1815} |
| `chromeOtherPssKb` | {'int': 1815} |
| `chromeProcesses` | {'int': 1815} |
| `chromeProfiles` | {'int': 1815} |
| `chromeRendererMaxPssKb` | {'int': 1815} |
| `chromeRendererPssKb` | {'int': 1815} |
| `chromeRenderers` | {'int': 1815} |
| `chromeTabs` | {'int': 1815} |
| `chromeTabsProbedProfiles` | {'int': 1815} |
| `chromeUtilityPssKb` | {'int': 1815} |
| `desktopPssKb` | {'int': 1815} |
| `hostPssKb` | {'int': 1815} |
| `initMode` | {'str': 1815} |
| `kind` | {'str': 1815} |
| `memAvailableKb` | {'int': 1815} |
| `memTotalKb` | {'int': 1815} |
| `memoryTuning` | {'bool': 1815} |
| `otherPssKb` | {'int': 1815} |
| `processes` | {'int': 1815} |
| `pssFallbackProcesses` | {'int': 1815} |
| `pssShmemKb` | {'int': 1815} |
| `shmemKb` | {'int': 1815} |
| `systemdProcesses` | {'int': 1815} |
| `systemdPssKb` | {'int': 1815} |
| `tmpfsDevShmKb` | {'int': 1815} |
| `tmpfsOtherKb` | {'int': 1815} |
| `tmpfsRunKb` | {'int': 1815} |
| `tmpfsRunUserKb` | {'int': 1815} |
| `tmpfsTailnetKb` | {'int': 1815} |
| `tmpfsTotalUsedKb` | {'int': 1815} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1815} |
| `boundedLogPssKb` | {'int': 1815} |
| `boxNodeOtherPssKb` | {'int': 1815} |
| `boxSystemPssKb` | {'int': 1815} |
| `cookiePersistPssKb` | {'int': 1815} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1815} |
| `desktopOtherPssKb` | {'int': 1815} |
| `egressTunnelPssKb` | {'int': 1815} |
| `execDaemonPrimaryPssKb` | {'int': 1815} |
| `execDaemonWindowProcesses` | {'int': 1815} |
| `execDaemonWindowPssKb` | {'int': 1815} |
| `exitWatchPssKb` | {'int': 1815} |
| `kind` | {'str': 1815} |
| `memoryTuning` | {'bool': 1815} |
| `memoryWatchPssKb` | {'int': 1815} |
| `picomPssKb` | {'int': 1815} |
| `playwrightServerPssKb` | {'int': 1815} |
| `playwrightWorkerPssKb` | {'int': 1815} |
| `sandHostPssKb` | {'int': 1815} |
| `sessionSyncPssKb` | {'int': 1815} |
| `storeFusePssKb` | {'int': 1815} |
| `supervisorPssKb` | {'int': 1815} |
| `systemdJournaldPssKb` | {'int': 1815} |
| `systemdOtherPssKb` | {'int': 1815} |
| `trustAnchorsPssKb` | {'int': 1815} |
| `uaGovernorPssKb` | {'int': 1815} |
| `unrecognizedNodeProcesses` | {'int': 1815} |
| `unrecognizedNodePssKb` | {'int': 1815} |
| `unrecognizedOtherPssKb` | {'int': 1815} |
| `webBotAuthPssKb` | {'int': 1815} |
| `websockifyPssKb` | {'int': 1815} |
| `windowRouterPssKb` | {'int': 1815} |
| `x11vncPssKb` | {'int': 1815} |
| `xfcePanelPssKb` | {'int': 1815} |
| `xfwm4PssKb` | {'int': 1815} |
| `xvfbPssKb` | {'int': 1815} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 348} |
| `kind` | {'str': 348} |
| `source` | {'str': 348} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1815 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
