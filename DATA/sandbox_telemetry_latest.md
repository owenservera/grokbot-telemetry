# sandbox_telemetry_parse — 2026-12-29 11:35:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1432273 lines=2042
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 924 |
| `process_role_sample` | 924 |
| `store_fuse_start` | 186 |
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
| `chromeBrowserPssKb` | {'int': 924} |
| `chromeGpuPssKb` | {'int': 924} |
| `chromeOtherPssKb` | {'int': 924} |
| `chromeProcesses` | {'int': 924} |
| `chromeProfiles` | {'int': 924} |
| `chromeRendererMaxPssKb` | {'int': 924} |
| `chromeRendererPssKb` | {'int': 924} |
| `chromeRenderers` | {'int': 924} |
| `chromeTabs` | {'int': 924} |
| `chromeTabsProbedProfiles` | {'int': 924} |
| `chromeUtilityPssKb` | {'int': 924} |
| `desktopPssKb` | {'int': 924} |
| `hostPssKb` | {'int': 924} |
| `initMode` | {'str': 924} |
| `kind` | {'str': 924} |
| `memAvailableKb` | {'int': 924} |
| `memTotalKb` | {'int': 924} |
| `memoryTuning` | {'bool': 924} |
| `otherPssKb` | {'int': 924} |
| `processes` | {'int': 924} |
| `pssFallbackProcesses` | {'int': 924} |
| `pssShmemKb` | {'int': 924} |
| `shmemKb` | {'int': 924} |
| `systemdProcesses` | {'int': 924} |
| `systemdPssKb` | {'int': 924} |
| `tmpfsDevShmKb` | {'int': 924} |
| `tmpfsOtherKb` | {'int': 924} |
| `tmpfsRunKb` | {'int': 924} |
| `tmpfsRunUserKb` | {'int': 924} |
| `tmpfsTailnetKb` | {'int': 924} |
| `tmpfsTotalUsedKb` | {'int': 924} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 924} |
| `boundedLogPssKb` | {'int': 924} |
| `boxNodeOtherPssKb` | {'int': 924} |
| `boxSystemPssKb` | {'int': 924} |
| `cookiePersistPssKb` | {'int': 924} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 924} |
| `desktopOtherPssKb` | {'int': 924} |
| `egressTunnelPssKb` | {'int': 924} |
| `execDaemonPrimaryPssKb` | {'int': 924} |
| `execDaemonWindowProcesses` | {'int': 924} |
| `execDaemonWindowPssKb` | {'int': 924} |
| `exitWatchPssKb` | {'int': 924} |
| `kind` | {'str': 924} |
| `memoryTuning` | {'bool': 924} |
| `memoryWatchPssKb` | {'int': 924} |
| `picomPssKb` | {'int': 924} |
| `playwrightServerPssKb` | {'int': 924} |
| `playwrightWorkerPssKb` | {'int': 924} |
| `sandHostPssKb` | {'int': 924} |
| `sessionSyncPssKb` | {'int': 924} |
| `storeFusePssKb` | {'int': 924} |
| `supervisorPssKb` | {'int': 924} |
| `systemdJournaldPssKb` | {'int': 924} |
| `systemdOtherPssKb` | {'int': 924} |
| `trustAnchorsPssKb` | {'int': 924} |
| `uaGovernorPssKb` | {'int': 924} |
| `unrecognizedNodeProcesses` | {'int': 924} |
| `unrecognizedNodePssKb` | {'int': 924} |
| `unrecognizedOtherPssKb` | {'int': 924} |
| `webBotAuthPssKb` | {'int': 924} |
| `websockifyPssKb` | {'int': 924} |
| `windowRouterPssKb` | {'int': 924} |
| `x11vncPssKb` | {'int': 924} |
| `xfcePanelPssKb` | {'int': 924} |
| `xfwm4PssKb` | {'int': 924} |
| `xvfbPssKb` | {'int': 924} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 186} |
| `kind` | {'str': 186} |
| `source` | {'str': 186} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=924 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
