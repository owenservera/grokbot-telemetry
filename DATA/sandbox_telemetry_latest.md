# sandbox_telemetry_parse — 2026-12-31 22:14:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5263968 lines=7510
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3396 |
| `process_role_sample` | 3396 |
| `store_fuse_start` | 706 |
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
| `chromeBrowserPssKb` | {'int': 3396} |
| `chromeGpuPssKb` | {'int': 3396} |
| `chromeOtherPssKb` | {'int': 3396} |
| `chromeProcesses` | {'int': 3396} |
| `chromeProfiles` | {'int': 3396} |
| `chromeRendererMaxPssKb` | {'int': 3396} |
| `chromeRendererPssKb` | {'int': 3396} |
| `chromeRenderers` | {'int': 3396} |
| `chromeTabs` | {'int': 3396} |
| `chromeTabsProbedProfiles` | {'int': 3396} |
| `chromeUtilityPssKb` | {'int': 3396} |
| `desktopPssKb` | {'int': 3396} |
| `hostPssKb` | {'int': 3396} |
| `initMode` | {'str': 3396} |
| `kind` | {'str': 3396} |
| `memAvailableKb` | {'int': 3396} |
| `memTotalKb` | {'int': 3396} |
| `memoryTuning` | {'bool': 3396} |
| `otherPssKb` | {'int': 3396} |
| `processes` | {'int': 3396} |
| `pssFallbackProcesses` | {'int': 3396} |
| `pssShmemKb` | {'int': 3396} |
| `shmemKb` | {'int': 3396} |
| `systemdProcesses` | {'int': 3396} |
| `systemdPssKb` | {'int': 3396} |
| `tmpfsDevShmKb` | {'int': 3396} |
| `tmpfsOtherKb` | {'int': 3396} |
| `tmpfsRunKb` | {'int': 3396} |
| `tmpfsRunUserKb` | {'int': 3396} |
| `tmpfsTailnetKb` | {'int': 3396} |
| `tmpfsTotalUsedKb` | {'int': 3396} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3396} |
| `boundedLogPssKb` | {'int': 3396} |
| `boxNodeOtherPssKb` | {'int': 3396} |
| `boxSystemPssKb` | {'int': 3396} |
| `cookiePersistPssKb` | {'int': 3396} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3396} |
| `desktopOtherPssKb` | {'int': 3396} |
| `egressTunnelPssKb` | {'int': 3396} |
| `execDaemonPrimaryPssKb` | {'int': 3396} |
| `execDaemonWindowProcesses` | {'int': 3396} |
| `execDaemonWindowPssKb` | {'int': 3396} |
| `exitWatchPssKb` | {'int': 3396} |
| `kind` | {'str': 3396} |
| `memoryTuning` | {'bool': 3396} |
| `memoryWatchPssKb` | {'int': 3396} |
| `picomPssKb` | {'int': 3396} |
| `playwrightServerPssKb` | {'int': 3396} |
| `playwrightWorkerPssKb` | {'int': 3396} |
| `sandHostPssKb` | {'int': 3396} |
| `sessionSyncPssKb` | {'int': 3396} |
| `storeFusePssKb` | {'int': 3396} |
| `supervisorPssKb` | {'int': 3396} |
| `systemdJournaldPssKb` | {'int': 3396} |
| `systemdOtherPssKb` | {'int': 3396} |
| `trustAnchorsPssKb` | {'int': 3396} |
| `uaGovernorPssKb` | {'int': 3396} |
| `unrecognizedNodeProcesses` | {'int': 3396} |
| `unrecognizedNodePssKb` | {'int': 3396} |
| `unrecognizedOtherPssKb` | {'int': 3396} |
| `webBotAuthPssKb` | {'int': 3396} |
| `websockifyPssKb` | {'int': 3396} |
| `windowRouterPssKb` | {'int': 3396} |
| `x11vncPssKb` | {'int': 3396} |
| `xfcePanelPssKb` | {'int': 3396} |
| `xfwm4PssKb` | {'int': 3396} |
| `xvfbPssKb` | {'int': 3396} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 706} |
| `kind` | {'str': 706} |
| `source` | {'str': 706} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3396 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
