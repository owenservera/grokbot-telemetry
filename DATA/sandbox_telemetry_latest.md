# sandbox_telemetry_parse — 2026-12-30 17:27:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3419192 lines=4855
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2206 |
| `process_role_sample` | 2206 |
| `store_fuse_start` | 435 |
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
| `chromeBrowserPssKb` | {'int': 2206} |
| `chromeGpuPssKb` | {'int': 2206} |
| `chromeOtherPssKb` | {'int': 2206} |
| `chromeProcesses` | {'int': 2206} |
| `chromeProfiles` | {'int': 2206} |
| `chromeRendererMaxPssKb` | {'int': 2206} |
| `chromeRendererPssKb` | {'int': 2206} |
| `chromeRenderers` | {'int': 2206} |
| `chromeTabs` | {'int': 2206} |
| `chromeTabsProbedProfiles` | {'int': 2206} |
| `chromeUtilityPssKb` | {'int': 2206} |
| `desktopPssKb` | {'int': 2206} |
| `hostPssKb` | {'int': 2206} |
| `initMode` | {'str': 2206} |
| `kind` | {'str': 2206} |
| `memAvailableKb` | {'int': 2206} |
| `memTotalKb` | {'int': 2206} |
| `memoryTuning` | {'bool': 2206} |
| `otherPssKb` | {'int': 2206} |
| `processes` | {'int': 2206} |
| `pssFallbackProcesses` | {'int': 2206} |
| `pssShmemKb` | {'int': 2206} |
| `shmemKb` | {'int': 2206} |
| `systemdProcesses` | {'int': 2206} |
| `systemdPssKb` | {'int': 2206} |
| `tmpfsDevShmKb` | {'int': 2206} |
| `tmpfsOtherKb` | {'int': 2206} |
| `tmpfsRunKb` | {'int': 2206} |
| `tmpfsRunUserKb` | {'int': 2206} |
| `tmpfsTailnetKb` | {'int': 2206} |
| `tmpfsTotalUsedKb` | {'int': 2206} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2206} |
| `boundedLogPssKb` | {'int': 2206} |
| `boxNodeOtherPssKb` | {'int': 2206} |
| `boxSystemPssKb` | {'int': 2206} |
| `cookiePersistPssKb` | {'int': 2206} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2206} |
| `desktopOtherPssKb` | {'int': 2206} |
| `egressTunnelPssKb` | {'int': 2206} |
| `execDaemonPrimaryPssKb` | {'int': 2206} |
| `execDaemonWindowProcesses` | {'int': 2206} |
| `execDaemonWindowPssKb` | {'int': 2206} |
| `exitWatchPssKb` | {'int': 2206} |
| `kind` | {'str': 2206} |
| `memoryTuning` | {'bool': 2206} |
| `memoryWatchPssKb` | {'int': 2206} |
| `picomPssKb` | {'int': 2206} |
| `playwrightServerPssKb` | {'int': 2206} |
| `playwrightWorkerPssKb` | {'int': 2206} |
| `sandHostPssKb` | {'int': 2206} |
| `sessionSyncPssKb` | {'int': 2206} |
| `storeFusePssKb` | {'int': 2206} |
| `supervisorPssKb` | {'int': 2206} |
| `systemdJournaldPssKb` | {'int': 2206} |
| `systemdOtherPssKb` | {'int': 2206} |
| `trustAnchorsPssKb` | {'int': 2206} |
| `uaGovernorPssKb` | {'int': 2206} |
| `unrecognizedNodeProcesses` | {'int': 2206} |
| `unrecognizedNodePssKb` | {'int': 2206} |
| `unrecognizedOtherPssKb` | {'int': 2206} |
| `webBotAuthPssKb` | {'int': 2206} |
| `websockifyPssKb` | {'int': 2206} |
| `windowRouterPssKb` | {'int': 2206} |
| `x11vncPssKb` | {'int': 2206} |
| `xfcePanelPssKb` | {'int': 2206} |
| `xfwm4PssKb` | {'int': 2206} |
| `xvfbPssKb` | {'int': 2206} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 435} |
| `kind` | {'str': 435} |
| `source` | {'str': 435} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2206 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
