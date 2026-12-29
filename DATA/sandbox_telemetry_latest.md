# sandbox_telemetry_parse — 2026-12-29 13:08:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1531369 lines=2183
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 988 |
| `process_role_sample` | 988 |
| `store_fuse_start` | 199 |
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
| `chromeBrowserPssKb` | {'int': 988} |
| `chromeGpuPssKb` | {'int': 988} |
| `chromeOtherPssKb` | {'int': 988} |
| `chromeProcesses` | {'int': 988} |
| `chromeProfiles` | {'int': 988} |
| `chromeRendererMaxPssKb` | {'int': 988} |
| `chromeRendererPssKb` | {'int': 988} |
| `chromeRenderers` | {'int': 988} |
| `chromeTabs` | {'int': 988} |
| `chromeTabsProbedProfiles` | {'int': 988} |
| `chromeUtilityPssKb` | {'int': 988} |
| `desktopPssKb` | {'int': 988} |
| `hostPssKb` | {'int': 988} |
| `initMode` | {'str': 988} |
| `kind` | {'str': 988} |
| `memAvailableKb` | {'int': 988} |
| `memTotalKb` | {'int': 988} |
| `memoryTuning` | {'bool': 988} |
| `otherPssKb` | {'int': 988} |
| `processes` | {'int': 988} |
| `pssFallbackProcesses` | {'int': 988} |
| `pssShmemKb` | {'int': 988} |
| `shmemKb` | {'int': 988} |
| `systemdProcesses` | {'int': 988} |
| `systemdPssKb` | {'int': 988} |
| `tmpfsDevShmKb` | {'int': 988} |
| `tmpfsOtherKb` | {'int': 988} |
| `tmpfsRunKb` | {'int': 988} |
| `tmpfsRunUserKb` | {'int': 988} |
| `tmpfsTailnetKb` | {'int': 988} |
| `tmpfsTotalUsedKb` | {'int': 988} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 988} |
| `boundedLogPssKb` | {'int': 988} |
| `boxNodeOtherPssKb` | {'int': 988} |
| `boxSystemPssKb` | {'int': 988} |
| `cookiePersistPssKb` | {'int': 988} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 988} |
| `desktopOtherPssKb` | {'int': 988} |
| `egressTunnelPssKb` | {'int': 988} |
| `execDaemonPrimaryPssKb` | {'int': 988} |
| `execDaemonWindowProcesses` | {'int': 988} |
| `execDaemonWindowPssKb` | {'int': 988} |
| `exitWatchPssKb` | {'int': 988} |
| `kind` | {'str': 988} |
| `memoryTuning` | {'bool': 988} |
| `memoryWatchPssKb` | {'int': 988} |
| `picomPssKb` | {'int': 988} |
| `playwrightServerPssKb` | {'int': 988} |
| `playwrightWorkerPssKb` | {'int': 988} |
| `sandHostPssKb` | {'int': 988} |
| `sessionSyncPssKb` | {'int': 988} |
| `storeFusePssKb` | {'int': 988} |
| `supervisorPssKb` | {'int': 988} |
| `systemdJournaldPssKb` | {'int': 988} |
| `systemdOtherPssKb` | {'int': 988} |
| `trustAnchorsPssKb` | {'int': 988} |
| `uaGovernorPssKb` | {'int': 988} |
| `unrecognizedNodeProcesses` | {'int': 988} |
| `unrecognizedNodePssKb` | {'int': 988} |
| `unrecognizedOtherPssKb` | {'int': 988} |
| `webBotAuthPssKb` | {'int': 988} |
| `websockifyPssKb` | {'int': 988} |
| `windowRouterPssKb` | {'int': 988} |
| `x11vncPssKb` | {'int': 988} |
| `xfcePanelPssKb` | {'int': 988} |
| `xfwm4PssKb` | {'int': 988} |
| `xvfbPssKb` | {'int': 988} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 199} |
| `kind` | {'str': 199} |
| `source` | {'str': 199} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=988 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
