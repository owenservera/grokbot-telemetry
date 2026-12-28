# sandbox_telemetry_parse — 2026-12-28 18:06:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=257767 lines=373
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 166 |
| `process_role_sample` | 166 |
| `store_fuse_start` | 33 |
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
| `chromeBrowserPssKb` | {'int': 166} |
| `chromeGpuPssKb` | {'int': 166} |
| `chromeOtherPssKb` | {'int': 166} |
| `chromeProcesses` | {'int': 166} |
| `chromeProfiles` | {'int': 166} |
| `chromeRendererMaxPssKb` | {'int': 166} |
| `chromeRendererPssKb` | {'int': 166} |
| `chromeRenderers` | {'int': 166} |
| `chromeTabs` | {'int': 166} |
| `chromeTabsProbedProfiles` | {'int': 166} |
| `chromeUtilityPssKb` | {'int': 166} |
| `desktopPssKb` | {'int': 166} |
| `hostPssKb` | {'int': 166} |
| `initMode` | {'str': 166} |
| `kind` | {'str': 166} |
| `memAvailableKb` | {'int': 166} |
| `memTotalKb` | {'int': 166} |
| `memoryTuning` | {'bool': 166} |
| `otherPssKb` | {'int': 166} |
| `processes` | {'int': 166} |
| `pssFallbackProcesses` | {'int': 166} |
| `pssShmemKb` | {'int': 166} |
| `shmemKb` | {'int': 166} |
| `systemdProcesses` | {'int': 166} |
| `systemdPssKb` | {'int': 166} |
| `tmpfsDevShmKb` | {'int': 166} |
| `tmpfsOtherKb` | {'int': 166} |
| `tmpfsRunKb` | {'int': 166} |
| `tmpfsRunUserKb` | {'int': 166} |
| `tmpfsTailnetKb` | {'int': 166} |
| `tmpfsTotalUsedKb` | {'int': 166} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 166} |
| `boundedLogPssKb` | {'int': 166} |
| `boxNodeOtherPssKb` | {'int': 166} |
| `boxSystemPssKb` | {'int': 166} |
| `cookiePersistPssKb` | {'int': 166} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 166} |
| `desktopOtherPssKb` | {'int': 166} |
| `egressTunnelPssKb` | {'int': 166} |
| `execDaemonPrimaryPssKb` | {'int': 166} |
| `execDaemonWindowProcesses` | {'int': 166} |
| `execDaemonWindowPssKb` | {'int': 166} |
| `exitWatchPssKb` | {'int': 166} |
| `kind` | {'str': 166} |
| `memoryTuning` | {'bool': 166} |
| `memoryWatchPssKb` | {'int': 166} |
| `picomPssKb` | {'int': 166} |
| `playwrightServerPssKb` | {'int': 166} |
| `playwrightWorkerPssKb` | {'int': 166} |
| `sandHostPssKb` | {'int': 166} |
| `sessionSyncPssKb` | {'int': 166} |
| `storeFusePssKb` | {'int': 166} |
| `supervisorPssKb` | {'int': 166} |
| `systemdJournaldPssKb` | {'int': 166} |
| `systemdOtherPssKb` | {'int': 166} |
| `trustAnchorsPssKb` | {'int': 166} |
| `uaGovernorPssKb` | {'int': 166} |
| `unrecognizedNodeProcesses` | {'int': 166} |
| `unrecognizedNodePssKb` | {'int': 166} |
| `unrecognizedOtherPssKb` | {'int': 166} |
| `webBotAuthPssKb` | {'int': 166} |
| `websockifyPssKb` | {'int': 166} |
| `windowRouterPssKb` | {'int': 166} |
| `x11vncPssKb` | {'int': 166} |
| `xfcePanelPssKb` | {'int': 166} |
| `xfwm4PssKb` | {'int': 166} |
| `xvfbPssKb` | {'int': 166} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 33} |
| `kind` | {'str': 33} |
| `source` | {'str': 33} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=166 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
