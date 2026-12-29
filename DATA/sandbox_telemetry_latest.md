# sandbox_telemetry_parse — 2026-12-29 10:17:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1346883 lines=1918
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 869 |
| `process_role_sample` | 869 |
| `store_fuse_start` | 172 |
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
| `chromeBrowserPssKb` | {'int': 869} |
| `chromeGpuPssKb` | {'int': 869} |
| `chromeOtherPssKb` | {'int': 869} |
| `chromeProcesses` | {'int': 869} |
| `chromeProfiles` | {'int': 869} |
| `chromeRendererMaxPssKb` | {'int': 869} |
| `chromeRendererPssKb` | {'int': 869} |
| `chromeRenderers` | {'int': 869} |
| `chromeTabs` | {'int': 869} |
| `chromeTabsProbedProfiles` | {'int': 869} |
| `chromeUtilityPssKb` | {'int': 869} |
| `desktopPssKb` | {'int': 869} |
| `hostPssKb` | {'int': 869} |
| `initMode` | {'str': 869} |
| `kind` | {'str': 869} |
| `memAvailableKb` | {'int': 869} |
| `memTotalKb` | {'int': 869} |
| `memoryTuning` | {'bool': 869} |
| `otherPssKb` | {'int': 869} |
| `processes` | {'int': 869} |
| `pssFallbackProcesses` | {'int': 869} |
| `pssShmemKb` | {'int': 869} |
| `shmemKb` | {'int': 869} |
| `systemdProcesses` | {'int': 869} |
| `systemdPssKb` | {'int': 869} |
| `tmpfsDevShmKb` | {'int': 869} |
| `tmpfsOtherKb` | {'int': 869} |
| `tmpfsRunKb` | {'int': 869} |
| `tmpfsRunUserKb` | {'int': 869} |
| `tmpfsTailnetKb` | {'int': 869} |
| `tmpfsTotalUsedKb` | {'int': 869} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 869} |
| `boundedLogPssKb` | {'int': 869} |
| `boxNodeOtherPssKb` | {'int': 869} |
| `boxSystemPssKb` | {'int': 869} |
| `cookiePersistPssKb` | {'int': 869} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 869} |
| `desktopOtherPssKb` | {'int': 869} |
| `egressTunnelPssKb` | {'int': 869} |
| `execDaemonPrimaryPssKb` | {'int': 869} |
| `execDaemonWindowProcesses` | {'int': 869} |
| `execDaemonWindowPssKb` | {'int': 869} |
| `exitWatchPssKb` | {'int': 869} |
| `kind` | {'str': 869} |
| `memoryTuning` | {'bool': 869} |
| `memoryWatchPssKb` | {'int': 869} |
| `picomPssKb` | {'int': 869} |
| `playwrightServerPssKb` | {'int': 869} |
| `playwrightWorkerPssKb` | {'int': 869} |
| `sandHostPssKb` | {'int': 869} |
| `sessionSyncPssKb` | {'int': 869} |
| `storeFusePssKb` | {'int': 869} |
| `supervisorPssKb` | {'int': 869} |
| `systemdJournaldPssKb` | {'int': 869} |
| `systemdOtherPssKb` | {'int': 869} |
| `trustAnchorsPssKb` | {'int': 869} |
| `uaGovernorPssKb` | {'int': 869} |
| `unrecognizedNodeProcesses` | {'int': 869} |
| `unrecognizedNodePssKb` | {'int': 869} |
| `unrecognizedOtherPssKb` | {'int': 869} |
| `webBotAuthPssKb` | {'int': 869} |
| `websockifyPssKb` | {'int': 869} |
| `windowRouterPssKb` | {'int': 869} |
| `x11vncPssKb` | {'int': 869} |
| `xfcePanelPssKb` | {'int': 869} |
| `xfwm4PssKb` | {'int': 869} |
| `xvfbPssKb` | {'int': 869} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 172} |
| `kind` | {'str': 172} |
| `source` | {'str': 172} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=869 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
