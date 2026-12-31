# sandbox_telemetry_parse — 2026-12-31 09:31:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4449072 lines=6333
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2871 |
| `process_role_sample` | 2871 |
| `store_fuse_start` | 579 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2871} |
| `chromeGpuPssKb` | {'int': 2871} |
| `chromeOtherPssKb` | {'int': 2871} |
| `chromeProcesses` | {'int': 2871} |
| `chromeProfiles` | {'int': 2871} |
| `chromeRendererMaxPssKb` | {'int': 2871} |
| `chromeRendererPssKb` | {'int': 2871} |
| `chromeRenderers` | {'int': 2871} |
| `chromeTabs` | {'int': 2871} |
| `chromeTabsProbedProfiles` | {'int': 2871} |
| `chromeUtilityPssKb` | {'int': 2871} |
| `desktopPssKb` | {'int': 2871} |
| `hostPssKb` | {'int': 2871} |
| `initMode` | {'str': 2871} |
| `kind` | {'str': 2871} |
| `memAvailableKb` | {'int': 2871} |
| `memTotalKb` | {'int': 2871} |
| `memoryTuning` | {'bool': 2871} |
| `otherPssKb` | {'int': 2871} |
| `processes` | {'int': 2871} |
| `pssFallbackProcesses` | {'int': 2871} |
| `pssShmemKb` | {'int': 2871} |
| `shmemKb` | {'int': 2871} |
| `systemdProcesses` | {'int': 2871} |
| `systemdPssKb` | {'int': 2871} |
| `tmpfsDevShmKb` | {'int': 2871} |
| `tmpfsOtherKb` | {'int': 2871} |
| `tmpfsRunKb` | {'int': 2871} |
| `tmpfsRunUserKb` | {'int': 2871} |
| `tmpfsTailnetKb` | {'int': 2871} |
| `tmpfsTotalUsedKb` | {'int': 2871} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2871} |
| `boundedLogPssKb` | {'int': 2871} |
| `boxNodeOtherPssKb` | {'int': 2871} |
| `boxSystemPssKb` | {'int': 2871} |
| `cookiePersistPssKb` | {'int': 2871} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2871} |
| `desktopOtherPssKb` | {'int': 2871} |
| `egressTunnelPssKb` | {'int': 2871} |
| `execDaemonPrimaryPssKb` | {'int': 2871} |
| `execDaemonWindowProcesses` | {'int': 2871} |
| `execDaemonWindowPssKb` | {'int': 2871} |
| `exitWatchPssKb` | {'int': 2871} |
| `kind` | {'str': 2871} |
| `memoryTuning` | {'bool': 2871} |
| `memoryWatchPssKb` | {'int': 2871} |
| `picomPssKb` | {'int': 2871} |
| `playwrightServerPssKb` | {'int': 2871} |
| `playwrightWorkerPssKb` | {'int': 2871} |
| `sandHostPssKb` | {'int': 2871} |
| `sessionSyncPssKb` | {'int': 2871} |
| `storeFusePssKb` | {'int': 2871} |
| `supervisorPssKb` | {'int': 2871} |
| `systemdJournaldPssKb` | {'int': 2871} |
| `systemdOtherPssKb` | {'int': 2871} |
| `trustAnchorsPssKb` | {'int': 2871} |
| `uaGovernorPssKb` | {'int': 2871} |
| `unrecognizedNodeProcesses` | {'int': 2871} |
| `unrecognizedNodePssKb` | {'int': 2871} |
| `unrecognizedOtherPssKb` | {'int': 2871} |
| `webBotAuthPssKb` | {'int': 2871} |
| `websockifyPssKb` | {'int': 2871} |
| `windowRouterPssKb` | {'int': 2871} |
| `x11vncPssKb` | {'int': 2871} |
| `xfcePanelPssKb` | {'int': 2871} |
| `xfwm4PssKb` | {'int': 2871} |
| `xvfbPssKb` | {'int': 2871} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 579} |
| `kind` | {'str': 579} |
| `source` | {'str': 579} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2871 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
