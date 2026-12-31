# sandbox_telemetry_parse — 2026-12-31 14:56:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4810365 lines=6850
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3104 |
| `process_role_sample` | 3104 |
| `store_fuse_start` | 630 |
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
| `chromeBrowserPssKb` | {'int': 3104} |
| `chromeGpuPssKb` | {'int': 3104} |
| `chromeOtherPssKb` | {'int': 3104} |
| `chromeProcesses` | {'int': 3104} |
| `chromeProfiles` | {'int': 3104} |
| `chromeRendererMaxPssKb` | {'int': 3104} |
| `chromeRendererPssKb` | {'int': 3104} |
| `chromeRenderers` | {'int': 3104} |
| `chromeTabs` | {'int': 3104} |
| `chromeTabsProbedProfiles` | {'int': 3104} |
| `chromeUtilityPssKb` | {'int': 3104} |
| `desktopPssKb` | {'int': 3104} |
| `hostPssKb` | {'int': 3104} |
| `initMode` | {'str': 3104} |
| `kind` | {'str': 3104} |
| `memAvailableKb` | {'int': 3104} |
| `memTotalKb` | {'int': 3104} |
| `memoryTuning` | {'bool': 3104} |
| `otherPssKb` | {'int': 3104} |
| `processes` | {'int': 3104} |
| `pssFallbackProcesses` | {'int': 3104} |
| `pssShmemKb` | {'int': 3104} |
| `shmemKb` | {'int': 3104} |
| `systemdProcesses` | {'int': 3104} |
| `systemdPssKb` | {'int': 3104} |
| `tmpfsDevShmKb` | {'int': 3104} |
| `tmpfsOtherKb` | {'int': 3104} |
| `tmpfsRunKb` | {'int': 3104} |
| `tmpfsRunUserKb` | {'int': 3104} |
| `tmpfsTailnetKb` | {'int': 3104} |
| `tmpfsTotalUsedKb` | {'int': 3104} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3104} |
| `boundedLogPssKb` | {'int': 3104} |
| `boxNodeOtherPssKb` | {'int': 3104} |
| `boxSystemPssKb` | {'int': 3104} |
| `cookiePersistPssKb` | {'int': 3104} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3104} |
| `desktopOtherPssKb` | {'int': 3104} |
| `egressTunnelPssKb` | {'int': 3104} |
| `execDaemonPrimaryPssKb` | {'int': 3104} |
| `execDaemonWindowProcesses` | {'int': 3104} |
| `execDaemonWindowPssKb` | {'int': 3104} |
| `exitWatchPssKb` | {'int': 3104} |
| `kind` | {'str': 3104} |
| `memoryTuning` | {'bool': 3104} |
| `memoryWatchPssKb` | {'int': 3104} |
| `picomPssKb` | {'int': 3104} |
| `playwrightServerPssKb` | {'int': 3104} |
| `playwrightWorkerPssKb` | {'int': 3104} |
| `sandHostPssKb` | {'int': 3104} |
| `sessionSyncPssKb` | {'int': 3104} |
| `storeFusePssKb` | {'int': 3104} |
| `supervisorPssKb` | {'int': 3104} |
| `systemdJournaldPssKb` | {'int': 3104} |
| `systemdOtherPssKb` | {'int': 3104} |
| `trustAnchorsPssKb` | {'int': 3104} |
| `uaGovernorPssKb` | {'int': 3104} |
| `unrecognizedNodeProcesses` | {'int': 3104} |
| `unrecognizedNodePssKb` | {'int': 3104} |
| `unrecognizedOtherPssKb` | {'int': 3104} |
| `webBotAuthPssKb` | {'int': 3104} |
| `websockifyPssKb` | {'int': 3104} |
| `windowRouterPssKb` | {'int': 3104} |
| `x11vncPssKb` | {'int': 3104} |
| `xfcePanelPssKb` | {'int': 3104} |
| `xfwm4PssKb` | {'int': 3104} |
| `xvfbPssKb` | {'int': 3104} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 630} |
| `kind` | {'str': 630} |
| `source` | {'str': 630} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3104 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
