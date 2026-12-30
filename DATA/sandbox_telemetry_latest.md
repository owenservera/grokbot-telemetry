# sandbox_telemetry_parse — 2026-12-30 10:26:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2964824 lines=4207
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1914 |
| `process_role_sample` | 1914 |
| `store_fuse_start` | 371 |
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
| `chromeBrowserPssKb` | {'int': 1914} |
| `chromeGpuPssKb` | {'int': 1914} |
| `chromeOtherPssKb` | {'int': 1914} |
| `chromeProcesses` | {'int': 1914} |
| `chromeProfiles` | {'int': 1914} |
| `chromeRendererMaxPssKb` | {'int': 1914} |
| `chromeRendererPssKb` | {'int': 1914} |
| `chromeRenderers` | {'int': 1914} |
| `chromeTabs` | {'int': 1914} |
| `chromeTabsProbedProfiles` | {'int': 1914} |
| `chromeUtilityPssKb` | {'int': 1914} |
| `desktopPssKb` | {'int': 1914} |
| `hostPssKb` | {'int': 1914} |
| `initMode` | {'str': 1914} |
| `kind` | {'str': 1914} |
| `memAvailableKb` | {'int': 1914} |
| `memTotalKb` | {'int': 1914} |
| `memoryTuning` | {'bool': 1914} |
| `otherPssKb` | {'int': 1914} |
| `processes` | {'int': 1914} |
| `pssFallbackProcesses` | {'int': 1914} |
| `pssShmemKb` | {'int': 1914} |
| `shmemKb` | {'int': 1914} |
| `systemdProcesses` | {'int': 1914} |
| `systemdPssKb` | {'int': 1914} |
| `tmpfsDevShmKb` | {'int': 1914} |
| `tmpfsOtherKb` | {'int': 1914} |
| `tmpfsRunKb` | {'int': 1914} |
| `tmpfsRunUserKb` | {'int': 1914} |
| `tmpfsTailnetKb` | {'int': 1914} |
| `tmpfsTotalUsedKb` | {'int': 1914} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1914} |
| `boundedLogPssKb` | {'int': 1914} |
| `boxNodeOtherPssKb` | {'int': 1914} |
| `boxSystemPssKb` | {'int': 1914} |
| `cookiePersistPssKb` | {'int': 1914} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1914} |
| `desktopOtherPssKb` | {'int': 1914} |
| `egressTunnelPssKb` | {'int': 1914} |
| `execDaemonPrimaryPssKb` | {'int': 1914} |
| `execDaemonWindowProcesses` | {'int': 1914} |
| `execDaemonWindowPssKb` | {'int': 1914} |
| `exitWatchPssKb` | {'int': 1914} |
| `kind` | {'str': 1914} |
| `memoryTuning` | {'bool': 1914} |
| `memoryWatchPssKb` | {'int': 1914} |
| `picomPssKb` | {'int': 1914} |
| `playwrightServerPssKb` | {'int': 1914} |
| `playwrightWorkerPssKb` | {'int': 1914} |
| `sandHostPssKb` | {'int': 1914} |
| `sessionSyncPssKb` | {'int': 1914} |
| `storeFusePssKb` | {'int': 1914} |
| `supervisorPssKb` | {'int': 1914} |
| `systemdJournaldPssKb` | {'int': 1914} |
| `systemdOtherPssKb` | {'int': 1914} |
| `trustAnchorsPssKb` | {'int': 1914} |
| `uaGovernorPssKb` | {'int': 1914} |
| `unrecognizedNodeProcesses` | {'int': 1914} |
| `unrecognizedNodePssKb` | {'int': 1914} |
| `unrecognizedOtherPssKb` | {'int': 1914} |
| `webBotAuthPssKb` | {'int': 1914} |
| `websockifyPssKb` | {'int': 1914} |
| `windowRouterPssKb` | {'int': 1914} |
| `x11vncPssKb` | {'int': 1914} |
| `xfcePanelPssKb` | {'int': 1914} |
| `xfwm4PssKb` | {'int': 1914} |
| `xvfbPssKb` | {'int': 1914} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 371} |
| `kind` | {'str': 371} |
| `source` | {'str': 371} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1914 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
