# sandbox_telemetry_parse — 2026-12-30 10:05:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2939975 lines=4171
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1898 |
| `process_role_sample` | 1898 |
| `store_fuse_start` | 367 |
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
| `chromeBrowserPssKb` | {'int': 1898} |
| `chromeGpuPssKb` | {'int': 1898} |
| `chromeOtherPssKb` | {'int': 1898} |
| `chromeProcesses` | {'int': 1898} |
| `chromeProfiles` | {'int': 1898} |
| `chromeRendererMaxPssKb` | {'int': 1898} |
| `chromeRendererPssKb` | {'int': 1898} |
| `chromeRenderers` | {'int': 1898} |
| `chromeTabs` | {'int': 1898} |
| `chromeTabsProbedProfiles` | {'int': 1898} |
| `chromeUtilityPssKb` | {'int': 1898} |
| `desktopPssKb` | {'int': 1898} |
| `hostPssKb` | {'int': 1898} |
| `initMode` | {'str': 1898} |
| `kind` | {'str': 1898} |
| `memAvailableKb` | {'int': 1898} |
| `memTotalKb` | {'int': 1898} |
| `memoryTuning` | {'bool': 1898} |
| `otherPssKb` | {'int': 1898} |
| `processes` | {'int': 1898} |
| `pssFallbackProcesses` | {'int': 1898} |
| `pssShmemKb` | {'int': 1898} |
| `shmemKb` | {'int': 1898} |
| `systemdProcesses` | {'int': 1898} |
| `systemdPssKb` | {'int': 1898} |
| `tmpfsDevShmKb` | {'int': 1898} |
| `tmpfsOtherKb` | {'int': 1898} |
| `tmpfsRunKb` | {'int': 1898} |
| `tmpfsRunUserKb` | {'int': 1898} |
| `tmpfsTailnetKb` | {'int': 1898} |
| `tmpfsTotalUsedKb` | {'int': 1898} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1898} |
| `boundedLogPssKb` | {'int': 1898} |
| `boxNodeOtherPssKb` | {'int': 1898} |
| `boxSystemPssKb` | {'int': 1898} |
| `cookiePersistPssKb` | {'int': 1898} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1898} |
| `desktopOtherPssKb` | {'int': 1898} |
| `egressTunnelPssKb` | {'int': 1898} |
| `execDaemonPrimaryPssKb` | {'int': 1898} |
| `execDaemonWindowProcesses` | {'int': 1898} |
| `execDaemonWindowPssKb` | {'int': 1898} |
| `exitWatchPssKb` | {'int': 1898} |
| `kind` | {'str': 1898} |
| `memoryTuning` | {'bool': 1898} |
| `memoryWatchPssKb` | {'int': 1898} |
| `picomPssKb` | {'int': 1898} |
| `playwrightServerPssKb` | {'int': 1898} |
| `playwrightWorkerPssKb` | {'int': 1898} |
| `sandHostPssKb` | {'int': 1898} |
| `sessionSyncPssKb` | {'int': 1898} |
| `storeFusePssKb` | {'int': 1898} |
| `supervisorPssKb` | {'int': 1898} |
| `systemdJournaldPssKb` | {'int': 1898} |
| `systemdOtherPssKb` | {'int': 1898} |
| `trustAnchorsPssKb` | {'int': 1898} |
| `uaGovernorPssKb` | {'int': 1898} |
| `unrecognizedNodeProcesses` | {'int': 1898} |
| `unrecognizedNodePssKb` | {'int': 1898} |
| `unrecognizedOtherPssKb` | {'int': 1898} |
| `webBotAuthPssKb` | {'int': 1898} |
| `websockifyPssKb` | {'int': 1898} |
| `windowRouterPssKb` | {'int': 1898} |
| `x11vncPssKb` | {'int': 1898} |
| `xfcePanelPssKb` | {'int': 1898} |
| `xfwm4PssKb` | {'int': 1898} |
| `xvfbPssKb` | {'int': 1898} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 367} |
| `kind` | {'str': 367} |
| `source` | {'str': 367} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1898 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
