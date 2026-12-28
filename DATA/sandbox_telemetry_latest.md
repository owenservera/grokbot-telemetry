# sandbox_telemetry_parse — 2026-12-28 18:16:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=267111 lines=387
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 172 |
| `process_role_sample` | 172 |
| `store_fuse_start` | 35 |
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
| `chromeBrowserPssKb` | {'int': 172} |
| `chromeGpuPssKb` | {'int': 172} |
| `chromeOtherPssKb` | {'int': 172} |
| `chromeProcesses` | {'int': 172} |
| `chromeProfiles` | {'int': 172} |
| `chromeRendererMaxPssKb` | {'int': 172} |
| `chromeRendererPssKb` | {'int': 172} |
| `chromeRenderers` | {'int': 172} |
| `chromeTabs` | {'int': 172} |
| `chromeTabsProbedProfiles` | {'int': 172} |
| `chromeUtilityPssKb` | {'int': 172} |
| `desktopPssKb` | {'int': 172} |
| `hostPssKb` | {'int': 172} |
| `initMode` | {'str': 172} |
| `kind` | {'str': 172} |
| `memAvailableKb` | {'int': 172} |
| `memTotalKb` | {'int': 172} |
| `memoryTuning` | {'bool': 172} |
| `otherPssKb` | {'int': 172} |
| `processes` | {'int': 172} |
| `pssFallbackProcesses` | {'int': 172} |
| `pssShmemKb` | {'int': 172} |
| `shmemKb` | {'int': 172} |
| `systemdProcesses` | {'int': 172} |
| `systemdPssKb` | {'int': 172} |
| `tmpfsDevShmKb` | {'int': 172} |
| `tmpfsOtherKb` | {'int': 172} |
| `tmpfsRunKb` | {'int': 172} |
| `tmpfsRunUserKb` | {'int': 172} |
| `tmpfsTailnetKb` | {'int': 172} |
| `tmpfsTotalUsedKb` | {'int': 172} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 172} |
| `boundedLogPssKb` | {'int': 172} |
| `boxNodeOtherPssKb` | {'int': 172} |
| `boxSystemPssKb` | {'int': 172} |
| `cookiePersistPssKb` | {'int': 172} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 172} |
| `desktopOtherPssKb` | {'int': 172} |
| `egressTunnelPssKb` | {'int': 172} |
| `execDaemonPrimaryPssKb` | {'int': 172} |
| `execDaemonWindowProcesses` | {'int': 172} |
| `execDaemonWindowPssKb` | {'int': 172} |
| `exitWatchPssKb` | {'int': 172} |
| `kind` | {'str': 172} |
| `memoryTuning` | {'bool': 172} |
| `memoryWatchPssKb` | {'int': 172} |
| `picomPssKb` | {'int': 172} |
| `playwrightServerPssKb` | {'int': 172} |
| `playwrightWorkerPssKb` | {'int': 172} |
| `sandHostPssKb` | {'int': 172} |
| `sessionSyncPssKb` | {'int': 172} |
| `storeFusePssKb` | {'int': 172} |
| `supervisorPssKb` | {'int': 172} |
| `systemdJournaldPssKb` | {'int': 172} |
| `systemdOtherPssKb` | {'int': 172} |
| `trustAnchorsPssKb` | {'int': 172} |
| `uaGovernorPssKb` | {'int': 172} |
| `unrecognizedNodeProcesses` | {'int': 172} |
| `unrecognizedNodePssKb` | {'int': 172} |
| `unrecognizedOtherPssKb` | {'int': 172} |
| `webBotAuthPssKb` | {'int': 172} |
| `websockifyPssKb` | {'int': 172} |
| `windowRouterPssKb` | {'int': 172} |
| `x11vncPssKb` | {'int': 172} |
| `xfcePanelPssKb` | {'int': 172} |
| `xfwm4PssKb` | {'int': 172} |
| `xvfbPssKb` | {'int': 172} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 35} |
| `kind` | {'str': 35} |
| `source` | {'str': 35} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=172 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
