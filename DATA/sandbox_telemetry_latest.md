# sandbox_telemetry_parse — 2026-12-30 14:39:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3233082 lines=4590
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2087 |
| `process_role_sample` | 2087 |
| `store_fuse_start` | 408 |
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
| `chromeBrowserPssKb` | {'int': 2087} |
| `chromeGpuPssKb` | {'int': 2087} |
| `chromeOtherPssKb` | {'int': 2087} |
| `chromeProcesses` | {'int': 2087} |
| `chromeProfiles` | {'int': 2087} |
| `chromeRendererMaxPssKb` | {'int': 2087} |
| `chromeRendererPssKb` | {'int': 2087} |
| `chromeRenderers` | {'int': 2087} |
| `chromeTabs` | {'int': 2087} |
| `chromeTabsProbedProfiles` | {'int': 2087} |
| `chromeUtilityPssKb` | {'int': 2087} |
| `desktopPssKb` | {'int': 2087} |
| `hostPssKb` | {'int': 2087} |
| `initMode` | {'str': 2087} |
| `kind` | {'str': 2087} |
| `memAvailableKb` | {'int': 2087} |
| `memTotalKb` | {'int': 2087} |
| `memoryTuning` | {'bool': 2087} |
| `otherPssKb` | {'int': 2087} |
| `processes` | {'int': 2087} |
| `pssFallbackProcesses` | {'int': 2087} |
| `pssShmemKb` | {'int': 2087} |
| `shmemKb` | {'int': 2087} |
| `systemdProcesses` | {'int': 2087} |
| `systemdPssKb` | {'int': 2087} |
| `tmpfsDevShmKb` | {'int': 2087} |
| `tmpfsOtherKb` | {'int': 2087} |
| `tmpfsRunKb` | {'int': 2087} |
| `tmpfsRunUserKb` | {'int': 2087} |
| `tmpfsTailnetKb` | {'int': 2087} |
| `tmpfsTotalUsedKb` | {'int': 2087} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2087} |
| `boundedLogPssKb` | {'int': 2087} |
| `boxNodeOtherPssKb` | {'int': 2087} |
| `boxSystemPssKb` | {'int': 2087} |
| `cookiePersistPssKb` | {'int': 2087} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2087} |
| `desktopOtherPssKb` | {'int': 2087} |
| `egressTunnelPssKb` | {'int': 2087} |
| `execDaemonPrimaryPssKb` | {'int': 2087} |
| `execDaemonWindowProcesses` | {'int': 2087} |
| `execDaemonWindowPssKb` | {'int': 2087} |
| `exitWatchPssKb` | {'int': 2087} |
| `kind` | {'str': 2087} |
| `memoryTuning` | {'bool': 2087} |
| `memoryWatchPssKb` | {'int': 2087} |
| `picomPssKb` | {'int': 2087} |
| `playwrightServerPssKb` | {'int': 2087} |
| `playwrightWorkerPssKb` | {'int': 2087} |
| `sandHostPssKb` | {'int': 2087} |
| `sessionSyncPssKb` | {'int': 2087} |
| `storeFusePssKb` | {'int': 2087} |
| `supervisorPssKb` | {'int': 2087} |
| `systemdJournaldPssKb` | {'int': 2087} |
| `systemdOtherPssKb` | {'int': 2087} |
| `trustAnchorsPssKb` | {'int': 2087} |
| `uaGovernorPssKb` | {'int': 2087} |
| `unrecognizedNodeProcesses` | {'int': 2087} |
| `unrecognizedNodePssKb` | {'int': 2087} |
| `unrecognizedOtherPssKb` | {'int': 2087} |
| `webBotAuthPssKb` | {'int': 2087} |
| `websockifyPssKb` | {'int': 2087} |
| `windowRouterPssKb` | {'int': 2087} |
| `x11vncPssKb` | {'int': 2087} |
| `xfcePanelPssKb` | {'int': 2087} |
| `xfwm4PssKb` | {'int': 2087} |
| `xvfbPssKb` | {'int': 2087} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 408} |
| `kind` | {'str': 408} |
| `source` | {'str': 408} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2087 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
