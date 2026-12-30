# sandbox_telemetry_parse — 2026-12-30 21:32:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3679831 lines=5231
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2375 |
| `process_role_sample` | 2375 |
| `store_fuse_start` | 471 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2375} |
| `chromeGpuPssKb` | {'int': 2375} |
| `chromeOtherPssKb` | {'int': 2375} |
| `chromeProcesses` | {'int': 2375} |
| `chromeProfiles` | {'int': 2375} |
| `chromeRendererMaxPssKb` | {'int': 2375} |
| `chromeRendererPssKb` | {'int': 2375} |
| `chromeRenderers` | {'int': 2375} |
| `chromeTabs` | {'int': 2375} |
| `chromeTabsProbedProfiles` | {'int': 2375} |
| `chromeUtilityPssKb` | {'int': 2375} |
| `desktopPssKb` | {'int': 2375} |
| `hostPssKb` | {'int': 2375} |
| `initMode` | {'str': 2375} |
| `kind` | {'str': 2375} |
| `memAvailableKb` | {'int': 2375} |
| `memTotalKb` | {'int': 2375} |
| `memoryTuning` | {'bool': 2375} |
| `otherPssKb` | {'int': 2375} |
| `processes` | {'int': 2375} |
| `pssFallbackProcesses` | {'int': 2375} |
| `pssShmemKb` | {'int': 2375} |
| `shmemKb` | {'int': 2375} |
| `systemdProcesses` | {'int': 2375} |
| `systemdPssKb` | {'int': 2375} |
| `tmpfsDevShmKb` | {'int': 2375} |
| `tmpfsOtherKb` | {'int': 2375} |
| `tmpfsRunKb` | {'int': 2375} |
| `tmpfsRunUserKb` | {'int': 2375} |
| `tmpfsTailnetKb` | {'int': 2375} |
| `tmpfsTotalUsedKb` | {'int': 2375} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2375} |
| `boundedLogPssKb` | {'int': 2375} |
| `boxNodeOtherPssKb` | {'int': 2375} |
| `boxSystemPssKb` | {'int': 2375} |
| `cookiePersistPssKb` | {'int': 2375} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2375} |
| `desktopOtherPssKb` | {'int': 2375} |
| `egressTunnelPssKb` | {'int': 2375} |
| `execDaemonPrimaryPssKb` | {'int': 2375} |
| `execDaemonWindowProcesses` | {'int': 2375} |
| `execDaemonWindowPssKb` | {'int': 2375} |
| `exitWatchPssKb` | {'int': 2375} |
| `kind` | {'str': 2375} |
| `memoryTuning` | {'bool': 2375} |
| `memoryWatchPssKb` | {'int': 2375} |
| `picomPssKb` | {'int': 2375} |
| `playwrightServerPssKb` | {'int': 2375} |
| `playwrightWorkerPssKb` | {'int': 2375} |
| `sandHostPssKb` | {'int': 2375} |
| `sessionSyncPssKb` | {'int': 2375} |
| `storeFusePssKb` | {'int': 2375} |
| `supervisorPssKb` | {'int': 2375} |
| `systemdJournaldPssKb` | {'int': 2375} |
| `systemdOtherPssKb` | {'int': 2375} |
| `trustAnchorsPssKb` | {'int': 2375} |
| `uaGovernorPssKb` | {'int': 2375} |
| `unrecognizedNodeProcesses` | {'int': 2375} |
| `unrecognizedNodePssKb` | {'int': 2375} |
| `unrecognizedOtherPssKb` | {'int': 2375} |
| `webBotAuthPssKb` | {'int': 2375} |
| `websockifyPssKb` | {'int': 2375} |
| `windowRouterPssKb` | {'int': 2375} |
| `x11vncPssKb` | {'int': 2375} |
| `xfcePanelPssKb` | {'int': 2375} |
| `xfwm4PssKb` | {'int': 2375} |
| `xvfbPssKb` | {'int': 2375} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 471} |
| `kind` | {'str': 471} |
| `source` | {'str': 471} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2375 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
