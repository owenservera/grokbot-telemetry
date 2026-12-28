# sandbox_telemetry_parse — 2026-12-28 20:50:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=437816 lines=633
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 282 |
| `process_role_sample` | 282 |
| `store_fuse_start` | 61 |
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
| `chromeBrowserPssKb` | {'int': 282} |
| `chromeGpuPssKb` | {'int': 282} |
| `chromeOtherPssKb` | {'int': 282} |
| `chromeProcesses` | {'int': 282} |
| `chromeProfiles` | {'int': 282} |
| `chromeRendererMaxPssKb` | {'int': 282} |
| `chromeRendererPssKb` | {'int': 282} |
| `chromeRenderers` | {'int': 282} |
| `chromeTabs` | {'int': 282} |
| `chromeTabsProbedProfiles` | {'int': 282} |
| `chromeUtilityPssKb` | {'int': 282} |
| `desktopPssKb` | {'int': 282} |
| `hostPssKb` | {'int': 282} |
| `initMode` | {'str': 282} |
| `kind` | {'str': 282} |
| `memAvailableKb` | {'int': 282} |
| `memTotalKb` | {'int': 282} |
| `memoryTuning` | {'bool': 282} |
| `otherPssKb` | {'int': 282} |
| `processes` | {'int': 282} |
| `pssFallbackProcesses` | {'int': 282} |
| `pssShmemKb` | {'int': 282} |
| `shmemKb` | {'int': 282} |
| `systemdProcesses` | {'int': 282} |
| `systemdPssKb` | {'int': 282} |
| `tmpfsDevShmKb` | {'int': 282} |
| `tmpfsOtherKb` | {'int': 282} |
| `tmpfsRunKb` | {'int': 282} |
| `tmpfsRunUserKb` | {'int': 282} |
| `tmpfsTailnetKb` | {'int': 282} |
| `tmpfsTotalUsedKb` | {'int': 282} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 282} |
| `boundedLogPssKb` | {'int': 282} |
| `boxNodeOtherPssKb` | {'int': 282} |
| `boxSystemPssKb` | {'int': 282} |
| `cookiePersistPssKb` | {'int': 282} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 282} |
| `desktopOtherPssKb` | {'int': 282} |
| `egressTunnelPssKb` | {'int': 282} |
| `execDaemonPrimaryPssKb` | {'int': 282} |
| `execDaemonWindowProcesses` | {'int': 282} |
| `execDaemonWindowPssKb` | {'int': 282} |
| `exitWatchPssKb` | {'int': 282} |
| `kind` | {'str': 282} |
| `memoryTuning` | {'bool': 282} |
| `memoryWatchPssKb` | {'int': 282} |
| `picomPssKb` | {'int': 282} |
| `playwrightServerPssKb` | {'int': 282} |
| `playwrightWorkerPssKb` | {'int': 282} |
| `sandHostPssKb` | {'int': 282} |
| `sessionSyncPssKb` | {'int': 282} |
| `storeFusePssKb` | {'int': 282} |
| `supervisorPssKb` | {'int': 282} |
| `systemdJournaldPssKb` | {'int': 282} |
| `systemdOtherPssKb` | {'int': 282} |
| `trustAnchorsPssKb` | {'int': 282} |
| `uaGovernorPssKb` | {'int': 282} |
| `unrecognizedNodeProcesses` | {'int': 282} |
| `unrecognizedNodePssKb` | {'int': 282} |
| `unrecognizedOtherPssKb` | {'int': 282} |
| `webBotAuthPssKb` | {'int': 282} |
| `websockifyPssKb` | {'int': 282} |
| `windowRouterPssKb` | {'int': 282} |
| `x11vncPssKb` | {'int': 282} |
| `xfcePanelPssKb` | {'int': 282} |
| `xfwm4PssKb` | {'int': 282} |
| `xvfbPssKb` | {'int': 282} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 61} |
| `kind` | {'str': 61} |
| `source` | {'str': 61} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=282 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
