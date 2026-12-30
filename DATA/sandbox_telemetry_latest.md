# sandbox_telemetry_parse — 2026-12-30 17:27:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3419192 lines=4857
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2207 |
| `process_role_sample` | 2207 |
| `store_fuse_start` | 435 |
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
| `chromeBrowserPssKb` | {'int': 2207} |
| `chromeGpuPssKb` | {'int': 2207} |
| `chromeOtherPssKb` | {'int': 2207} |
| `chromeProcesses` | {'int': 2207} |
| `chromeProfiles` | {'int': 2207} |
| `chromeRendererMaxPssKb` | {'int': 2207} |
| `chromeRendererPssKb` | {'int': 2207} |
| `chromeRenderers` | {'int': 2207} |
| `chromeTabs` | {'int': 2207} |
| `chromeTabsProbedProfiles` | {'int': 2207} |
| `chromeUtilityPssKb` | {'int': 2207} |
| `desktopPssKb` | {'int': 2207} |
| `hostPssKb` | {'int': 2207} |
| `initMode` | {'str': 2207} |
| `kind` | {'str': 2207} |
| `memAvailableKb` | {'int': 2207} |
| `memTotalKb` | {'int': 2207} |
| `memoryTuning` | {'bool': 2207} |
| `otherPssKb` | {'int': 2207} |
| `processes` | {'int': 2207} |
| `pssFallbackProcesses` | {'int': 2207} |
| `pssShmemKb` | {'int': 2207} |
| `shmemKb` | {'int': 2207} |
| `systemdProcesses` | {'int': 2207} |
| `systemdPssKb` | {'int': 2207} |
| `tmpfsDevShmKb` | {'int': 2207} |
| `tmpfsOtherKb` | {'int': 2207} |
| `tmpfsRunKb` | {'int': 2207} |
| `tmpfsRunUserKb` | {'int': 2207} |
| `tmpfsTailnetKb` | {'int': 2207} |
| `tmpfsTotalUsedKb` | {'int': 2207} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2207} |
| `boundedLogPssKb` | {'int': 2207} |
| `boxNodeOtherPssKb` | {'int': 2207} |
| `boxSystemPssKb` | {'int': 2207} |
| `cookiePersistPssKb` | {'int': 2207} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2207} |
| `desktopOtherPssKb` | {'int': 2207} |
| `egressTunnelPssKb` | {'int': 2207} |
| `execDaemonPrimaryPssKb` | {'int': 2207} |
| `execDaemonWindowProcesses` | {'int': 2207} |
| `execDaemonWindowPssKb` | {'int': 2207} |
| `exitWatchPssKb` | {'int': 2207} |
| `kind` | {'str': 2207} |
| `memoryTuning` | {'bool': 2207} |
| `memoryWatchPssKb` | {'int': 2207} |
| `picomPssKb` | {'int': 2207} |
| `playwrightServerPssKb` | {'int': 2207} |
| `playwrightWorkerPssKb` | {'int': 2207} |
| `sandHostPssKb` | {'int': 2207} |
| `sessionSyncPssKb` | {'int': 2207} |
| `storeFusePssKb` | {'int': 2207} |
| `supervisorPssKb` | {'int': 2207} |
| `systemdJournaldPssKb` | {'int': 2207} |
| `systemdOtherPssKb` | {'int': 2207} |
| `trustAnchorsPssKb` | {'int': 2207} |
| `uaGovernorPssKb` | {'int': 2207} |
| `unrecognizedNodeProcesses` | {'int': 2207} |
| `unrecognizedNodePssKb` | {'int': 2207} |
| `unrecognizedOtherPssKb` | {'int': 2207} |
| `webBotAuthPssKb` | {'int': 2207} |
| `websockifyPssKb` | {'int': 2207} |
| `windowRouterPssKb` | {'int': 2207} |
| `x11vncPssKb` | {'int': 2207} |
| `xfcePanelPssKb` | {'int': 2207} |
| `xfwm4PssKb` | {'int': 2207} |
| `xvfbPssKb` | {'int': 2207} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 435} |
| `kind` | {'str': 435} |
| `source` | {'str': 435} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2207 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
