# sandbox_telemetry_parse — 2026-12-28 21:48:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=498261 lines=719
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 321 |
| `process_role_sample` | 321 |
| `store_fuse_start` | 69 |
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
| `chromeBrowserPssKb` | {'int': 321} |
| `chromeGpuPssKb` | {'int': 321} |
| `chromeOtherPssKb` | {'int': 321} |
| `chromeProcesses` | {'int': 321} |
| `chromeProfiles` | {'int': 321} |
| `chromeRendererMaxPssKb` | {'int': 321} |
| `chromeRendererPssKb` | {'int': 321} |
| `chromeRenderers` | {'int': 321} |
| `chromeTabs` | {'int': 321} |
| `chromeTabsProbedProfiles` | {'int': 321} |
| `chromeUtilityPssKb` | {'int': 321} |
| `desktopPssKb` | {'int': 321} |
| `hostPssKb` | {'int': 321} |
| `initMode` | {'str': 321} |
| `kind` | {'str': 321} |
| `memAvailableKb` | {'int': 321} |
| `memTotalKb` | {'int': 321} |
| `memoryTuning` | {'bool': 321} |
| `otherPssKb` | {'int': 321} |
| `processes` | {'int': 321} |
| `pssFallbackProcesses` | {'int': 321} |
| `pssShmemKb` | {'int': 321} |
| `shmemKb` | {'int': 321} |
| `systemdProcesses` | {'int': 321} |
| `systemdPssKb` | {'int': 321} |
| `tmpfsDevShmKb` | {'int': 321} |
| `tmpfsOtherKb` | {'int': 321} |
| `tmpfsRunKb` | {'int': 321} |
| `tmpfsRunUserKb` | {'int': 321} |
| `tmpfsTailnetKb` | {'int': 321} |
| `tmpfsTotalUsedKb` | {'int': 321} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 321} |
| `boundedLogPssKb` | {'int': 321} |
| `boxNodeOtherPssKb` | {'int': 321} |
| `boxSystemPssKb` | {'int': 321} |
| `cookiePersistPssKb` | {'int': 321} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 321} |
| `desktopOtherPssKb` | {'int': 321} |
| `egressTunnelPssKb` | {'int': 321} |
| `execDaemonPrimaryPssKb` | {'int': 321} |
| `execDaemonWindowProcesses` | {'int': 321} |
| `execDaemonWindowPssKb` | {'int': 321} |
| `exitWatchPssKb` | {'int': 321} |
| `kind` | {'str': 321} |
| `memoryTuning` | {'bool': 321} |
| `memoryWatchPssKb` | {'int': 321} |
| `picomPssKb` | {'int': 321} |
| `playwrightServerPssKb` | {'int': 321} |
| `playwrightWorkerPssKb` | {'int': 321} |
| `sandHostPssKb` | {'int': 321} |
| `sessionSyncPssKb` | {'int': 321} |
| `storeFusePssKb` | {'int': 321} |
| `supervisorPssKb` | {'int': 321} |
| `systemdJournaldPssKb` | {'int': 321} |
| `systemdOtherPssKb` | {'int': 321} |
| `trustAnchorsPssKb` | {'int': 321} |
| `uaGovernorPssKb` | {'int': 321} |
| `unrecognizedNodeProcesses` | {'int': 321} |
| `unrecognizedNodePssKb` | {'int': 321} |
| `unrecognizedOtherPssKb` | {'int': 321} |
| `webBotAuthPssKb` | {'int': 321} |
| `websockifyPssKb` | {'int': 321} |
| `windowRouterPssKb` | {'int': 321} |
| `x11vncPssKb` | {'int': 321} |
| `xfcePanelPssKb` | {'int': 321} |
| `xfwm4PssKb` | {'int': 321} |
| `xvfbPssKb` | {'int': 321} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 69} |
| `kind` | {'str': 69} |
| `source` | {'str': 69} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=321 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
