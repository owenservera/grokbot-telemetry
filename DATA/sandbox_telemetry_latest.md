# sandbox_telemetry_parse — 2026-12-31 17:51:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4998286 lines=7123
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3225 |
| `process_role_sample` | 3225 |
| `store_fuse_start` | 661 |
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
| `chromeBrowserPssKb` | {'int': 3225} |
| `chromeGpuPssKb` | {'int': 3225} |
| `chromeOtherPssKb` | {'int': 3225} |
| `chromeProcesses` | {'int': 3225} |
| `chromeProfiles` | {'int': 3225} |
| `chromeRendererMaxPssKb` | {'int': 3225} |
| `chromeRendererPssKb` | {'int': 3225} |
| `chromeRenderers` | {'int': 3225} |
| `chromeTabs` | {'int': 3225} |
| `chromeTabsProbedProfiles` | {'int': 3225} |
| `chromeUtilityPssKb` | {'int': 3225} |
| `desktopPssKb` | {'int': 3225} |
| `hostPssKb` | {'int': 3225} |
| `initMode` | {'str': 3225} |
| `kind` | {'str': 3225} |
| `memAvailableKb` | {'int': 3225} |
| `memTotalKb` | {'int': 3225} |
| `memoryTuning` | {'bool': 3225} |
| `otherPssKb` | {'int': 3225} |
| `processes` | {'int': 3225} |
| `pssFallbackProcesses` | {'int': 3225} |
| `pssShmemKb` | {'int': 3225} |
| `shmemKb` | {'int': 3225} |
| `systemdProcesses` | {'int': 3225} |
| `systemdPssKb` | {'int': 3225} |
| `tmpfsDevShmKb` | {'int': 3225} |
| `tmpfsOtherKb` | {'int': 3225} |
| `tmpfsRunKb` | {'int': 3225} |
| `tmpfsRunUserKb` | {'int': 3225} |
| `tmpfsTailnetKb` | {'int': 3225} |
| `tmpfsTotalUsedKb` | {'int': 3225} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3225} |
| `boundedLogPssKb` | {'int': 3225} |
| `boxNodeOtherPssKb` | {'int': 3225} |
| `boxSystemPssKb` | {'int': 3225} |
| `cookiePersistPssKb` | {'int': 3225} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3225} |
| `desktopOtherPssKb` | {'int': 3225} |
| `egressTunnelPssKb` | {'int': 3225} |
| `execDaemonPrimaryPssKb` | {'int': 3225} |
| `execDaemonWindowProcesses` | {'int': 3225} |
| `execDaemonWindowPssKb` | {'int': 3225} |
| `exitWatchPssKb` | {'int': 3225} |
| `kind` | {'str': 3225} |
| `memoryTuning` | {'bool': 3225} |
| `memoryWatchPssKb` | {'int': 3225} |
| `picomPssKb` | {'int': 3225} |
| `playwrightServerPssKb` | {'int': 3225} |
| `playwrightWorkerPssKb` | {'int': 3225} |
| `sandHostPssKb` | {'int': 3225} |
| `sessionSyncPssKb` | {'int': 3225} |
| `storeFusePssKb` | {'int': 3225} |
| `supervisorPssKb` | {'int': 3225} |
| `systemdJournaldPssKb` | {'int': 3225} |
| `systemdOtherPssKb` | {'int': 3225} |
| `trustAnchorsPssKb` | {'int': 3225} |
| `uaGovernorPssKb` | {'int': 3225} |
| `unrecognizedNodeProcesses` | {'int': 3225} |
| `unrecognizedNodePssKb` | {'int': 3225} |
| `unrecognizedOtherPssKb` | {'int': 3225} |
| `webBotAuthPssKb` | {'int': 3225} |
| `websockifyPssKb` | {'int': 3225} |
| `windowRouterPssKb` | {'int': 3225} |
| `x11vncPssKb` | {'int': 3225} |
| `xfcePanelPssKb` | {'int': 3225} |
| `xfwm4PssKb` | {'int': 3225} |
| `xvfbPssKb` | {'int': 3225} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 661} |
| `kind` | {'str': 661} |
| `source` | {'str': 661} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3225 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
