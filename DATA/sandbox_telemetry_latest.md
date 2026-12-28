# sandbox_telemetry_parse — 2026-12-28 18:55:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=310653 lines=451
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 200 |
| `process_role_sample` | 200 |
| `store_fuse_start` | 43 |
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
| `chromeBrowserPssKb` | {'int': 200} |
| `chromeGpuPssKb` | {'int': 200} |
| `chromeOtherPssKb` | {'int': 200} |
| `chromeProcesses` | {'int': 200} |
| `chromeProfiles` | {'int': 200} |
| `chromeRendererMaxPssKb` | {'int': 200} |
| `chromeRendererPssKb` | {'int': 200} |
| `chromeRenderers` | {'int': 200} |
| `chromeTabs` | {'int': 200} |
| `chromeTabsProbedProfiles` | {'int': 200} |
| `chromeUtilityPssKb` | {'int': 200} |
| `desktopPssKb` | {'int': 200} |
| `hostPssKb` | {'int': 200} |
| `initMode` | {'str': 200} |
| `kind` | {'str': 200} |
| `memAvailableKb` | {'int': 200} |
| `memTotalKb` | {'int': 200} |
| `memoryTuning` | {'bool': 200} |
| `otherPssKb` | {'int': 200} |
| `processes` | {'int': 200} |
| `pssFallbackProcesses` | {'int': 200} |
| `pssShmemKb` | {'int': 200} |
| `shmemKb` | {'int': 200} |
| `systemdProcesses` | {'int': 200} |
| `systemdPssKb` | {'int': 200} |
| `tmpfsDevShmKb` | {'int': 200} |
| `tmpfsOtherKb` | {'int': 200} |
| `tmpfsRunKb` | {'int': 200} |
| `tmpfsRunUserKb` | {'int': 200} |
| `tmpfsTailnetKb` | {'int': 200} |
| `tmpfsTotalUsedKb` | {'int': 200} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 200} |
| `boundedLogPssKb` | {'int': 200} |
| `boxNodeOtherPssKb` | {'int': 200} |
| `boxSystemPssKb` | {'int': 200} |
| `cookiePersistPssKb` | {'int': 200} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 200} |
| `desktopOtherPssKb` | {'int': 200} |
| `egressTunnelPssKb` | {'int': 200} |
| `execDaemonPrimaryPssKb` | {'int': 200} |
| `execDaemonWindowProcesses` | {'int': 200} |
| `execDaemonWindowPssKb` | {'int': 200} |
| `exitWatchPssKb` | {'int': 200} |
| `kind` | {'str': 200} |
| `memoryTuning` | {'bool': 200} |
| `memoryWatchPssKb` | {'int': 200} |
| `picomPssKb` | {'int': 200} |
| `playwrightServerPssKb` | {'int': 200} |
| `playwrightWorkerPssKb` | {'int': 200} |
| `sandHostPssKb` | {'int': 200} |
| `sessionSyncPssKb` | {'int': 200} |
| `storeFusePssKb` | {'int': 200} |
| `supervisorPssKb` | {'int': 200} |
| `systemdJournaldPssKb` | {'int': 200} |
| `systemdOtherPssKb` | {'int': 200} |
| `trustAnchorsPssKb` | {'int': 200} |
| `uaGovernorPssKb` | {'int': 200} |
| `unrecognizedNodeProcesses` | {'int': 200} |
| `unrecognizedNodePssKb` | {'int': 200} |
| `unrecognizedOtherPssKb` | {'int': 200} |
| `webBotAuthPssKb` | {'int': 200} |
| `websockifyPssKb` | {'int': 200} |
| `windowRouterPssKb` | {'int': 200} |
| `x11vncPssKb` | {'int': 200} |
| `xfcePanelPssKb` | {'int': 200} |
| `xfwm4PssKb` | {'int': 200} |
| `xvfbPssKb` | {'int': 200} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 43} |
| `kind` | {'str': 43} |
| `source` | {'str': 43} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=200 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
