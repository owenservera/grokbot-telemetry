# sandbox_telemetry_parse — 2026-12-30 18:03:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3448711 lines=4900
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2226 |
| `process_role_sample` | 2226 |
| `store_fuse_start` | 440 |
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
| `chromeBrowserPssKb` | {'int': 2226} |
| `chromeGpuPssKb` | {'int': 2226} |
| `chromeOtherPssKb` | {'int': 2226} |
| `chromeProcesses` | {'int': 2226} |
| `chromeProfiles` | {'int': 2226} |
| `chromeRendererMaxPssKb` | {'int': 2226} |
| `chromeRendererPssKb` | {'int': 2226} |
| `chromeRenderers` | {'int': 2226} |
| `chromeTabs` | {'int': 2226} |
| `chromeTabsProbedProfiles` | {'int': 2226} |
| `chromeUtilityPssKb` | {'int': 2226} |
| `desktopPssKb` | {'int': 2226} |
| `hostPssKb` | {'int': 2226} |
| `initMode` | {'str': 2226} |
| `kind` | {'str': 2226} |
| `memAvailableKb` | {'int': 2226} |
| `memTotalKb` | {'int': 2226} |
| `memoryTuning` | {'bool': 2226} |
| `otherPssKb` | {'int': 2226} |
| `processes` | {'int': 2226} |
| `pssFallbackProcesses` | {'int': 2226} |
| `pssShmemKb` | {'int': 2226} |
| `shmemKb` | {'int': 2226} |
| `systemdProcesses` | {'int': 2226} |
| `systemdPssKb` | {'int': 2226} |
| `tmpfsDevShmKb` | {'int': 2226} |
| `tmpfsOtherKb` | {'int': 2226} |
| `tmpfsRunKb` | {'int': 2226} |
| `tmpfsRunUserKb` | {'int': 2226} |
| `tmpfsTailnetKb` | {'int': 2226} |
| `tmpfsTotalUsedKb` | {'int': 2226} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2226} |
| `boundedLogPssKb` | {'int': 2226} |
| `boxNodeOtherPssKb` | {'int': 2226} |
| `boxSystemPssKb` | {'int': 2226} |
| `cookiePersistPssKb` | {'int': 2226} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2226} |
| `desktopOtherPssKb` | {'int': 2226} |
| `egressTunnelPssKb` | {'int': 2226} |
| `execDaemonPrimaryPssKb` | {'int': 2226} |
| `execDaemonWindowProcesses` | {'int': 2226} |
| `execDaemonWindowPssKb` | {'int': 2226} |
| `exitWatchPssKb` | {'int': 2226} |
| `kind` | {'str': 2226} |
| `memoryTuning` | {'bool': 2226} |
| `memoryWatchPssKb` | {'int': 2226} |
| `picomPssKb` | {'int': 2226} |
| `playwrightServerPssKb` | {'int': 2226} |
| `playwrightWorkerPssKb` | {'int': 2226} |
| `sandHostPssKb` | {'int': 2226} |
| `sessionSyncPssKb` | {'int': 2226} |
| `storeFusePssKb` | {'int': 2226} |
| `supervisorPssKb` | {'int': 2226} |
| `systemdJournaldPssKb` | {'int': 2226} |
| `systemdOtherPssKb` | {'int': 2226} |
| `trustAnchorsPssKb` | {'int': 2226} |
| `uaGovernorPssKb` | {'int': 2226} |
| `unrecognizedNodeProcesses` | {'int': 2226} |
| `unrecognizedNodePssKb` | {'int': 2226} |
| `unrecognizedOtherPssKb` | {'int': 2226} |
| `webBotAuthPssKb` | {'int': 2226} |
| `websockifyPssKb` | {'int': 2226} |
| `windowRouterPssKb` | {'int': 2226} |
| `x11vncPssKb` | {'int': 2226} |
| `xfcePanelPssKb` | {'int': 2226} |
| `xfwm4PssKb` | {'int': 2226} |
| `xvfbPssKb` | {'int': 2226} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 440} |
| `kind` | {'str': 440} |
| `source` | {'str': 440} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2226 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
