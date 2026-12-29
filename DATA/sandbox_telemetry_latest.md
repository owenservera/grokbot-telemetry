# sandbox_telemetry_parse — 2026-12-29 17:49:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1837835 lines=2617
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1186 |
| `process_role_sample` | 1186 |
| `store_fuse_start` | 237 |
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
| `chromeBrowserPssKb` | {'int': 1186} |
| `chromeGpuPssKb` | {'int': 1186} |
| `chromeOtherPssKb` | {'int': 1186} |
| `chromeProcesses` | {'int': 1186} |
| `chromeProfiles` | {'int': 1186} |
| `chromeRendererMaxPssKb` | {'int': 1186} |
| `chromeRendererPssKb` | {'int': 1186} |
| `chromeRenderers` | {'int': 1186} |
| `chromeTabs` | {'int': 1186} |
| `chromeTabsProbedProfiles` | {'int': 1186} |
| `chromeUtilityPssKb` | {'int': 1186} |
| `desktopPssKb` | {'int': 1186} |
| `hostPssKb` | {'int': 1186} |
| `initMode` | {'str': 1186} |
| `kind` | {'str': 1186} |
| `memAvailableKb` | {'int': 1186} |
| `memTotalKb` | {'int': 1186} |
| `memoryTuning` | {'bool': 1186} |
| `otherPssKb` | {'int': 1186} |
| `processes` | {'int': 1186} |
| `pssFallbackProcesses` | {'int': 1186} |
| `pssShmemKb` | {'int': 1186} |
| `shmemKb` | {'int': 1186} |
| `systemdProcesses` | {'int': 1186} |
| `systemdPssKb` | {'int': 1186} |
| `tmpfsDevShmKb` | {'int': 1186} |
| `tmpfsOtherKb` | {'int': 1186} |
| `tmpfsRunKb` | {'int': 1186} |
| `tmpfsRunUserKb` | {'int': 1186} |
| `tmpfsTailnetKb` | {'int': 1186} |
| `tmpfsTotalUsedKb` | {'int': 1186} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1186} |
| `boundedLogPssKb` | {'int': 1186} |
| `boxNodeOtherPssKb` | {'int': 1186} |
| `boxSystemPssKb` | {'int': 1186} |
| `cookiePersistPssKb` | {'int': 1186} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1186} |
| `desktopOtherPssKb` | {'int': 1186} |
| `egressTunnelPssKb` | {'int': 1186} |
| `execDaemonPrimaryPssKb` | {'int': 1186} |
| `execDaemonWindowProcesses` | {'int': 1186} |
| `execDaemonWindowPssKb` | {'int': 1186} |
| `exitWatchPssKb` | {'int': 1186} |
| `kind` | {'str': 1186} |
| `memoryTuning` | {'bool': 1186} |
| `memoryWatchPssKb` | {'int': 1186} |
| `picomPssKb` | {'int': 1186} |
| `playwrightServerPssKb` | {'int': 1186} |
| `playwrightWorkerPssKb` | {'int': 1186} |
| `sandHostPssKb` | {'int': 1186} |
| `sessionSyncPssKb` | {'int': 1186} |
| `storeFusePssKb` | {'int': 1186} |
| `supervisorPssKb` | {'int': 1186} |
| `systemdJournaldPssKb` | {'int': 1186} |
| `systemdOtherPssKb` | {'int': 1186} |
| `trustAnchorsPssKb` | {'int': 1186} |
| `uaGovernorPssKb` | {'int': 1186} |
| `unrecognizedNodeProcesses` | {'int': 1186} |
| `unrecognizedNodePssKb` | {'int': 1186} |
| `unrecognizedOtherPssKb` | {'int': 1186} |
| `webBotAuthPssKb` | {'int': 1186} |
| `websockifyPssKb` | {'int': 1186} |
| `windowRouterPssKb` | {'int': 1186} |
| `x11vncPssKb` | {'int': 1186} |
| `xfcePanelPssKb` | {'int': 1186} |
| `xfwm4PssKb` | {'int': 1186} |
| `xvfbPssKb` | {'int': 1186} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 237} |
| `kind` | {'str': 237} |
| `source` | {'str': 237} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1186 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
