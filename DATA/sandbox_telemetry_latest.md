# sandbox_telemetry_parse — 2026-12-30 08:55:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2857870 lines=4054
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1845 |
| `process_role_sample` | 1845 |
| `store_fuse_start` | 356 |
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
| `chromeBrowserPssKb` | {'int': 1845} |
| `chromeGpuPssKb` | {'int': 1845} |
| `chromeOtherPssKb` | {'int': 1845} |
| `chromeProcesses` | {'int': 1845} |
| `chromeProfiles` | {'int': 1845} |
| `chromeRendererMaxPssKb` | {'int': 1845} |
| `chromeRendererPssKb` | {'int': 1845} |
| `chromeRenderers` | {'int': 1845} |
| `chromeTabs` | {'int': 1845} |
| `chromeTabsProbedProfiles` | {'int': 1845} |
| `chromeUtilityPssKb` | {'int': 1845} |
| `desktopPssKb` | {'int': 1845} |
| `hostPssKb` | {'int': 1845} |
| `initMode` | {'str': 1845} |
| `kind` | {'str': 1845} |
| `memAvailableKb` | {'int': 1845} |
| `memTotalKb` | {'int': 1845} |
| `memoryTuning` | {'bool': 1845} |
| `otherPssKb` | {'int': 1845} |
| `processes` | {'int': 1845} |
| `pssFallbackProcesses` | {'int': 1845} |
| `pssShmemKb` | {'int': 1845} |
| `shmemKb` | {'int': 1845} |
| `systemdProcesses` | {'int': 1845} |
| `systemdPssKb` | {'int': 1845} |
| `tmpfsDevShmKb` | {'int': 1845} |
| `tmpfsOtherKb` | {'int': 1845} |
| `tmpfsRunKb` | {'int': 1845} |
| `tmpfsRunUserKb` | {'int': 1845} |
| `tmpfsTailnetKb` | {'int': 1845} |
| `tmpfsTotalUsedKb` | {'int': 1845} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1845} |
| `boundedLogPssKb` | {'int': 1845} |
| `boxNodeOtherPssKb` | {'int': 1845} |
| `boxSystemPssKb` | {'int': 1845} |
| `cookiePersistPssKb` | {'int': 1845} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1845} |
| `desktopOtherPssKb` | {'int': 1845} |
| `egressTunnelPssKb` | {'int': 1845} |
| `execDaemonPrimaryPssKb` | {'int': 1845} |
| `execDaemonWindowProcesses` | {'int': 1845} |
| `execDaemonWindowPssKb` | {'int': 1845} |
| `exitWatchPssKb` | {'int': 1845} |
| `kind` | {'str': 1845} |
| `memoryTuning` | {'bool': 1845} |
| `memoryWatchPssKb` | {'int': 1845} |
| `picomPssKb` | {'int': 1845} |
| `playwrightServerPssKb` | {'int': 1845} |
| `playwrightWorkerPssKb` | {'int': 1845} |
| `sandHostPssKb` | {'int': 1845} |
| `sessionSyncPssKb` | {'int': 1845} |
| `storeFusePssKb` | {'int': 1845} |
| `supervisorPssKb` | {'int': 1845} |
| `systemdJournaldPssKb` | {'int': 1845} |
| `systemdOtherPssKb` | {'int': 1845} |
| `trustAnchorsPssKb` | {'int': 1845} |
| `uaGovernorPssKb` | {'int': 1845} |
| `unrecognizedNodeProcesses` | {'int': 1845} |
| `unrecognizedNodePssKb` | {'int': 1845} |
| `unrecognizedOtherPssKb` | {'int': 1845} |
| `webBotAuthPssKb` | {'int': 1845} |
| `websockifyPssKb` | {'int': 1845} |
| `windowRouterPssKb` | {'int': 1845} |
| `x11vncPssKb` | {'int': 1845} |
| `xfcePanelPssKb` | {'int': 1845} |
| `xfwm4PssKb` | {'int': 1845} |
| `xvfbPssKb` | {'int': 1845} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 356} |
| `kind` | {'str': 356} |
| `source` | {'str': 356} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1845 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
