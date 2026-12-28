# sandbox_telemetry_parse — 2026-12-28 21:30:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=482694 lines=696
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 311 |
| `process_role_sample` | 311 |
| `store_fuse_start` | 66 |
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
| `chromeBrowserPssKb` | {'int': 311} |
| `chromeGpuPssKb` | {'int': 311} |
| `chromeOtherPssKb` | {'int': 311} |
| `chromeProcesses` | {'int': 311} |
| `chromeProfiles` | {'int': 311} |
| `chromeRendererMaxPssKb` | {'int': 311} |
| `chromeRendererPssKb` | {'int': 311} |
| `chromeRenderers` | {'int': 311} |
| `chromeTabs` | {'int': 311} |
| `chromeTabsProbedProfiles` | {'int': 311} |
| `chromeUtilityPssKb` | {'int': 311} |
| `desktopPssKb` | {'int': 311} |
| `hostPssKb` | {'int': 311} |
| `initMode` | {'str': 311} |
| `kind` | {'str': 311} |
| `memAvailableKb` | {'int': 311} |
| `memTotalKb` | {'int': 311} |
| `memoryTuning` | {'bool': 311} |
| `otherPssKb` | {'int': 311} |
| `processes` | {'int': 311} |
| `pssFallbackProcesses` | {'int': 311} |
| `pssShmemKb` | {'int': 311} |
| `shmemKb` | {'int': 311} |
| `systemdProcesses` | {'int': 311} |
| `systemdPssKb` | {'int': 311} |
| `tmpfsDevShmKb` | {'int': 311} |
| `tmpfsOtherKb` | {'int': 311} |
| `tmpfsRunKb` | {'int': 311} |
| `tmpfsRunUserKb` | {'int': 311} |
| `tmpfsTailnetKb` | {'int': 311} |
| `tmpfsTotalUsedKb` | {'int': 311} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 311} |
| `boundedLogPssKb` | {'int': 311} |
| `boxNodeOtherPssKb` | {'int': 311} |
| `boxSystemPssKb` | {'int': 311} |
| `cookiePersistPssKb` | {'int': 311} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 311} |
| `desktopOtherPssKb` | {'int': 311} |
| `egressTunnelPssKb` | {'int': 311} |
| `execDaemonPrimaryPssKb` | {'int': 311} |
| `execDaemonWindowProcesses` | {'int': 311} |
| `execDaemonWindowPssKb` | {'int': 311} |
| `exitWatchPssKb` | {'int': 311} |
| `kind` | {'str': 311} |
| `memoryTuning` | {'bool': 311} |
| `memoryWatchPssKb` | {'int': 311} |
| `picomPssKb` | {'int': 311} |
| `playwrightServerPssKb` | {'int': 311} |
| `playwrightWorkerPssKb` | {'int': 311} |
| `sandHostPssKb` | {'int': 311} |
| `sessionSyncPssKb` | {'int': 311} |
| `storeFusePssKb` | {'int': 311} |
| `supervisorPssKb` | {'int': 311} |
| `systemdJournaldPssKb` | {'int': 311} |
| `systemdOtherPssKb` | {'int': 311} |
| `trustAnchorsPssKb` | {'int': 311} |
| `uaGovernorPssKb` | {'int': 311} |
| `unrecognizedNodeProcesses` | {'int': 311} |
| `unrecognizedNodePssKb` | {'int': 311} |
| `unrecognizedOtherPssKb` | {'int': 311} |
| `webBotAuthPssKb` | {'int': 311} |
| `websockifyPssKb` | {'int': 311} |
| `windowRouterPssKb` | {'int': 311} |
| `x11vncPssKb` | {'int': 311} |
| `xfcePanelPssKb` | {'int': 311} |
| `xfwm4PssKb` | {'int': 311} |
| `xvfbPssKb` | {'int': 311} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 66} |
| `kind` | {'str': 66} |
| `source` | {'str': 66} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=311 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
