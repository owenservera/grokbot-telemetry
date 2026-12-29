# sandbox_telemetry_parse — 2026-12-29 08:43:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1231021 lines=1757
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 794 |
| `process_role_sample` | 794 |
| `store_fuse_start` | 161 |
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
| `chromeBrowserPssKb` | {'int': 794} |
| `chromeGpuPssKb` | {'int': 794} |
| `chromeOtherPssKb` | {'int': 794} |
| `chromeProcesses` | {'int': 794} |
| `chromeProfiles` | {'int': 794} |
| `chromeRendererMaxPssKb` | {'int': 794} |
| `chromeRendererPssKb` | {'int': 794} |
| `chromeRenderers` | {'int': 794} |
| `chromeTabs` | {'int': 794} |
| `chromeTabsProbedProfiles` | {'int': 794} |
| `chromeUtilityPssKb` | {'int': 794} |
| `desktopPssKb` | {'int': 794} |
| `hostPssKb` | {'int': 794} |
| `initMode` | {'str': 794} |
| `kind` | {'str': 794} |
| `memAvailableKb` | {'int': 794} |
| `memTotalKb` | {'int': 794} |
| `memoryTuning` | {'bool': 794} |
| `otherPssKb` | {'int': 794} |
| `processes` | {'int': 794} |
| `pssFallbackProcesses` | {'int': 794} |
| `pssShmemKb` | {'int': 794} |
| `shmemKb` | {'int': 794} |
| `systemdProcesses` | {'int': 794} |
| `systemdPssKb` | {'int': 794} |
| `tmpfsDevShmKb` | {'int': 794} |
| `tmpfsOtherKb` | {'int': 794} |
| `tmpfsRunKb` | {'int': 794} |
| `tmpfsRunUserKb` | {'int': 794} |
| `tmpfsTailnetKb` | {'int': 794} |
| `tmpfsTotalUsedKb` | {'int': 794} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 794} |
| `boundedLogPssKb` | {'int': 794} |
| `boxNodeOtherPssKb` | {'int': 794} |
| `boxSystemPssKb` | {'int': 794} |
| `cookiePersistPssKb` | {'int': 794} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 794} |
| `desktopOtherPssKb` | {'int': 794} |
| `egressTunnelPssKb` | {'int': 794} |
| `execDaemonPrimaryPssKb` | {'int': 794} |
| `execDaemonWindowProcesses` | {'int': 794} |
| `execDaemonWindowPssKb` | {'int': 794} |
| `exitWatchPssKb` | {'int': 794} |
| `kind` | {'str': 794} |
| `memoryTuning` | {'bool': 794} |
| `memoryWatchPssKb` | {'int': 794} |
| `picomPssKb` | {'int': 794} |
| `playwrightServerPssKb` | {'int': 794} |
| `playwrightWorkerPssKb` | {'int': 794} |
| `sandHostPssKb` | {'int': 794} |
| `sessionSyncPssKb` | {'int': 794} |
| `storeFusePssKb` | {'int': 794} |
| `supervisorPssKb` | {'int': 794} |
| `systemdJournaldPssKb` | {'int': 794} |
| `systemdOtherPssKb` | {'int': 794} |
| `trustAnchorsPssKb` | {'int': 794} |
| `uaGovernorPssKb` | {'int': 794} |
| `unrecognizedNodeProcesses` | {'int': 794} |
| `unrecognizedNodePssKb` | {'int': 794} |
| `unrecognizedOtherPssKb` | {'int': 794} |
| `webBotAuthPssKb` | {'int': 794} |
| `websockifyPssKb` | {'int': 794} |
| `windowRouterPssKb` | {'int': 794} |
| `x11vncPssKb` | {'int': 794} |
| `xfcePanelPssKb` | {'int': 794} |
| `xfwm4PssKb` | {'int': 794} |
| `xvfbPssKb` | {'int': 794} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 161} |
| `kind` | {'str': 161} |
| `source` | {'str': 161} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=794 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
