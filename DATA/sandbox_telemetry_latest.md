# sandbox_telemetry_parse — 2026-12-28 22:26:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=543201 lines=783
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 350 |
| `process_role_sample` | 350 |
| `store_fuse_start` | 75 |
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
| `chromeBrowserPssKb` | {'int': 350} |
| `chromeGpuPssKb` | {'int': 350} |
| `chromeOtherPssKb` | {'int': 350} |
| `chromeProcesses` | {'int': 350} |
| `chromeProfiles` | {'int': 350} |
| `chromeRendererMaxPssKb` | {'int': 350} |
| `chromeRendererPssKb` | {'int': 350} |
| `chromeRenderers` | {'int': 350} |
| `chromeTabs` | {'int': 350} |
| `chromeTabsProbedProfiles` | {'int': 350} |
| `chromeUtilityPssKb` | {'int': 350} |
| `desktopPssKb` | {'int': 350} |
| `hostPssKb` | {'int': 350} |
| `initMode` | {'str': 350} |
| `kind` | {'str': 350} |
| `memAvailableKb` | {'int': 350} |
| `memTotalKb` | {'int': 350} |
| `memoryTuning` | {'bool': 350} |
| `otherPssKb` | {'int': 350} |
| `processes` | {'int': 350} |
| `pssFallbackProcesses` | {'int': 350} |
| `pssShmemKb` | {'int': 350} |
| `shmemKb` | {'int': 350} |
| `systemdProcesses` | {'int': 350} |
| `systemdPssKb` | {'int': 350} |
| `tmpfsDevShmKb` | {'int': 350} |
| `tmpfsOtherKb` | {'int': 350} |
| `tmpfsRunKb` | {'int': 350} |
| `tmpfsRunUserKb` | {'int': 350} |
| `tmpfsTailnetKb` | {'int': 350} |
| `tmpfsTotalUsedKb` | {'int': 350} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 350} |
| `boundedLogPssKb` | {'int': 350} |
| `boxNodeOtherPssKb` | {'int': 350} |
| `boxSystemPssKb` | {'int': 350} |
| `cookiePersistPssKb` | {'int': 350} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 350} |
| `desktopOtherPssKb` | {'int': 350} |
| `egressTunnelPssKb` | {'int': 350} |
| `execDaemonPrimaryPssKb` | {'int': 350} |
| `execDaemonWindowProcesses` | {'int': 350} |
| `execDaemonWindowPssKb` | {'int': 350} |
| `exitWatchPssKb` | {'int': 350} |
| `kind` | {'str': 350} |
| `memoryTuning` | {'bool': 350} |
| `memoryWatchPssKb` | {'int': 350} |
| `picomPssKb` | {'int': 350} |
| `playwrightServerPssKb` | {'int': 350} |
| `playwrightWorkerPssKb` | {'int': 350} |
| `sandHostPssKb` | {'int': 350} |
| `sessionSyncPssKb` | {'int': 350} |
| `storeFusePssKb` | {'int': 350} |
| `supervisorPssKb` | {'int': 350} |
| `systemdJournaldPssKb` | {'int': 350} |
| `systemdOtherPssKb` | {'int': 350} |
| `trustAnchorsPssKb` | {'int': 350} |
| `uaGovernorPssKb` | {'int': 350} |
| `unrecognizedNodeProcesses` | {'int': 350} |
| `unrecognizedNodePssKb` | {'int': 350} |
| `unrecognizedOtherPssKb` | {'int': 350} |
| `webBotAuthPssKb` | {'int': 350} |
| `websockifyPssKb` | {'int': 350} |
| `windowRouterPssKb` | {'int': 350} |
| `x11vncPssKb` | {'int': 350} |
| `xfcePanelPssKb` | {'int': 350} |
| `xfwm4PssKb` | {'int': 350} |
| `xvfbPssKb` | {'int': 350} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 75} |
| `kind` | {'str': 75} |
| `source` | {'str': 75} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=350 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
