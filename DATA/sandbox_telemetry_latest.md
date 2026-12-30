# sandbox_telemetry_parse — 2026-12-30 07:42:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2783478 lines=3948
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1797 |
| `process_role_sample` | 1797 |
| `store_fuse_start` | 346 |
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
| `chromeBrowserPssKb` | {'int': 1797} |
| `chromeGpuPssKb` | {'int': 1797} |
| `chromeOtherPssKb` | {'int': 1797} |
| `chromeProcesses` | {'int': 1797} |
| `chromeProfiles` | {'int': 1797} |
| `chromeRendererMaxPssKb` | {'int': 1797} |
| `chromeRendererPssKb` | {'int': 1797} |
| `chromeRenderers` | {'int': 1797} |
| `chromeTabs` | {'int': 1797} |
| `chromeTabsProbedProfiles` | {'int': 1797} |
| `chromeUtilityPssKb` | {'int': 1797} |
| `desktopPssKb` | {'int': 1797} |
| `hostPssKb` | {'int': 1797} |
| `initMode` | {'str': 1797} |
| `kind` | {'str': 1797} |
| `memAvailableKb` | {'int': 1797} |
| `memTotalKb` | {'int': 1797} |
| `memoryTuning` | {'bool': 1797} |
| `otherPssKb` | {'int': 1797} |
| `processes` | {'int': 1797} |
| `pssFallbackProcesses` | {'int': 1797} |
| `pssShmemKb` | {'int': 1797} |
| `shmemKb` | {'int': 1797} |
| `systemdProcesses` | {'int': 1797} |
| `systemdPssKb` | {'int': 1797} |
| `tmpfsDevShmKb` | {'int': 1797} |
| `tmpfsOtherKb` | {'int': 1797} |
| `tmpfsRunKb` | {'int': 1797} |
| `tmpfsRunUserKb` | {'int': 1797} |
| `tmpfsTailnetKb` | {'int': 1797} |
| `tmpfsTotalUsedKb` | {'int': 1797} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1797} |
| `boundedLogPssKb` | {'int': 1797} |
| `boxNodeOtherPssKb` | {'int': 1797} |
| `boxSystemPssKb` | {'int': 1797} |
| `cookiePersistPssKb` | {'int': 1797} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1797} |
| `desktopOtherPssKb` | {'int': 1797} |
| `egressTunnelPssKb` | {'int': 1797} |
| `execDaemonPrimaryPssKb` | {'int': 1797} |
| `execDaemonWindowProcesses` | {'int': 1797} |
| `execDaemonWindowPssKb` | {'int': 1797} |
| `exitWatchPssKb` | {'int': 1797} |
| `kind` | {'str': 1797} |
| `memoryTuning` | {'bool': 1797} |
| `memoryWatchPssKb` | {'int': 1797} |
| `picomPssKb` | {'int': 1797} |
| `playwrightServerPssKb` | {'int': 1797} |
| `playwrightWorkerPssKb` | {'int': 1797} |
| `sandHostPssKb` | {'int': 1797} |
| `sessionSyncPssKb` | {'int': 1797} |
| `storeFusePssKb` | {'int': 1797} |
| `supervisorPssKb` | {'int': 1797} |
| `systemdJournaldPssKb` | {'int': 1797} |
| `systemdOtherPssKb` | {'int': 1797} |
| `trustAnchorsPssKb` | {'int': 1797} |
| `uaGovernorPssKb` | {'int': 1797} |
| `unrecognizedNodeProcesses` | {'int': 1797} |
| `unrecognizedNodePssKb` | {'int': 1797} |
| `unrecognizedOtherPssKb` | {'int': 1797} |
| `webBotAuthPssKb` | {'int': 1797} |
| `websockifyPssKb` | {'int': 1797} |
| `windowRouterPssKb` | {'int': 1797} |
| `x11vncPssKb` | {'int': 1797} |
| `xfcePanelPssKb` | {'int': 1797} |
| `xfwm4PssKb` | {'int': 1797} |
| `xvfbPssKb` | {'int': 1797} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 346} |
| `kind` | {'str': 346} |
| `source` | {'str': 346} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1797 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
