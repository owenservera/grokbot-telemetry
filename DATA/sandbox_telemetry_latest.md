# sandbox_telemetry_parse — 2026-12-29 10:00:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1326726 lines=1889
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 856 |
| `process_role_sample` | 856 |
| `store_fuse_start` | 169 |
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
| `chromeBrowserPssKb` | {'int': 856} |
| `chromeGpuPssKb` | {'int': 856} |
| `chromeOtherPssKb` | {'int': 856} |
| `chromeProcesses` | {'int': 856} |
| `chromeProfiles` | {'int': 856} |
| `chromeRendererMaxPssKb` | {'int': 856} |
| `chromeRendererPssKb` | {'int': 856} |
| `chromeRenderers` | {'int': 856} |
| `chromeTabs` | {'int': 856} |
| `chromeTabsProbedProfiles` | {'int': 856} |
| `chromeUtilityPssKb` | {'int': 856} |
| `desktopPssKb` | {'int': 856} |
| `hostPssKb` | {'int': 856} |
| `initMode` | {'str': 856} |
| `kind` | {'str': 856} |
| `memAvailableKb` | {'int': 856} |
| `memTotalKb` | {'int': 856} |
| `memoryTuning` | {'bool': 856} |
| `otherPssKb` | {'int': 856} |
| `processes` | {'int': 856} |
| `pssFallbackProcesses` | {'int': 856} |
| `pssShmemKb` | {'int': 856} |
| `shmemKb` | {'int': 856} |
| `systemdProcesses` | {'int': 856} |
| `systemdPssKb` | {'int': 856} |
| `tmpfsDevShmKb` | {'int': 856} |
| `tmpfsOtherKb` | {'int': 856} |
| `tmpfsRunKb` | {'int': 856} |
| `tmpfsRunUserKb` | {'int': 856} |
| `tmpfsTailnetKb` | {'int': 856} |
| `tmpfsTotalUsedKb` | {'int': 856} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 856} |
| `boundedLogPssKb` | {'int': 856} |
| `boxNodeOtherPssKb` | {'int': 856} |
| `boxSystemPssKb` | {'int': 856} |
| `cookiePersistPssKb` | {'int': 856} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 856} |
| `desktopOtherPssKb` | {'int': 856} |
| `egressTunnelPssKb` | {'int': 856} |
| `execDaemonPrimaryPssKb` | {'int': 856} |
| `execDaemonWindowProcesses` | {'int': 856} |
| `execDaemonWindowPssKb` | {'int': 856} |
| `exitWatchPssKb` | {'int': 856} |
| `kind` | {'str': 856} |
| `memoryTuning` | {'bool': 856} |
| `memoryWatchPssKb` | {'int': 856} |
| `picomPssKb` | {'int': 856} |
| `playwrightServerPssKb` | {'int': 856} |
| `playwrightWorkerPssKb` | {'int': 856} |
| `sandHostPssKb` | {'int': 856} |
| `sessionSyncPssKb` | {'int': 856} |
| `storeFusePssKb` | {'int': 856} |
| `supervisorPssKb` | {'int': 856} |
| `systemdJournaldPssKb` | {'int': 856} |
| `systemdOtherPssKb` | {'int': 856} |
| `trustAnchorsPssKb` | {'int': 856} |
| `uaGovernorPssKb` | {'int': 856} |
| `unrecognizedNodeProcesses` | {'int': 856} |
| `unrecognizedNodePssKb` | {'int': 856} |
| `unrecognizedOtherPssKb` | {'int': 856} |
| `webBotAuthPssKb` | {'int': 856} |
| `websockifyPssKb` | {'int': 856} |
| `windowRouterPssKb` | {'int': 856} |
| `x11vncPssKb` | {'int': 856} |
| `xfcePanelPssKb` | {'int': 856} |
| `xfwm4PssKb` | {'int': 856} |
| `xvfbPssKb` | {'int': 856} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 169} |
| `kind` | {'str': 169} |
| `source` | {'str': 169} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=856 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
