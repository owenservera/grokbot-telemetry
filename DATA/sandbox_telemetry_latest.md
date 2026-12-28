# sandbox_telemetry_parse — 2026-12-29 00:16:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=674900 lines=970
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 435 |
| `process_role_sample` | 435 |
| `store_fuse_start` | 92 |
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
| `chromeBrowserPssKb` | {'int': 435} |
| `chromeGpuPssKb` | {'int': 435} |
| `chromeOtherPssKb` | {'int': 435} |
| `chromeProcesses` | {'int': 435} |
| `chromeProfiles` | {'int': 435} |
| `chromeRendererMaxPssKb` | {'int': 435} |
| `chromeRendererPssKb` | {'int': 435} |
| `chromeRenderers` | {'int': 435} |
| `chromeTabs` | {'int': 435} |
| `chromeTabsProbedProfiles` | {'int': 435} |
| `chromeUtilityPssKb` | {'int': 435} |
| `desktopPssKb` | {'int': 435} |
| `hostPssKb` | {'int': 435} |
| `initMode` | {'str': 435} |
| `kind` | {'str': 435} |
| `memAvailableKb` | {'int': 435} |
| `memTotalKb` | {'int': 435} |
| `memoryTuning` | {'bool': 435} |
| `otherPssKb` | {'int': 435} |
| `processes` | {'int': 435} |
| `pssFallbackProcesses` | {'int': 435} |
| `pssShmemKb` | {'int': 435} |
| `shmemKb` | {'int': 435} |
| `systemdProcesses` | {'int': 435} |
| `systemdPssKb` | {'int': 435} |
| `tmpfsDevShmKb` | {'int': 435} |
| `tmpfsOtherKb` | {'int': 435} |
| `tmpfsRunKb` | {'int': 435} |
| `tmpfsRunUserKb` | {'int': 435} |
| `tmpfsTailnetKb` | {'int': 435} |
| `tmpfsTotalUsedKb` | {'int': 435} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 435} |
| `boundedLogPssKb` | {'int': 435} |
| `boxNodeOtherPssKb` | {'int': 435} |
| `boxSystemPssKb` | {'int': 435} |
| `cookiePersistPssKb` | {'int': 435} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 435} |
| `desktopOtherPssKb` | {'int': 435} |
| `egressTunnelPssKb` | {'int': 435} |
| `execDaemonPrimaryPssKb` | {'int': 435} |
| `execDaemonWindowProcesses` | {'int': 435} |
| `execDaemonWindowPssKb` | {'int': 435} |
| `exitWatchPssKb` | {'int': 435} |
| `kind` | {'str': 435} |
| `memoryTuning` | {'bool': 435} |
| `memoryWatchPssKb` | {'int': 435} |
| `picomPssKb` | {'int': 435} |
| `playwrightServerPssKb` | {'int': 435} |
| `playwrightWorkerPssKb` | {'int': 435} |
| `sandHostPssKb` | {'int': 435} |
| `sessionSyncPssKb` | {'int': 435} |
| `storeFusePssKb` | {'int': 435} |
| `supervisorPssKb` | {'int': 435} |
| `systemdJournaldPssKb` | {'int': 435} |
| `systemdOtherPssKb` | {'int': 435} |
| `trustAnchorsPssKb` | {'int': 435} |
| `uaGovernorPssKb` | {'int': 435} |
| `unrecognizedNodeProcesses` | {'int': 435} |
| `unrecognizedNodePssKb` | {'int': 435} |
| `unrecognizedOtherPssKb` | {'int': 435} |
| `webBotAuthPssKb` | {'int': 435} |
| `websockifyPssKb` | {'int': 435} |
| `windowRouterPssKb` | {'int': 435} |
| `x11vncPssKb` | {'int': 435} |
| `xfcePanelPssKb` | {'int': 435} |
| `xfwm4PssKb` | {'int': 435} |
| `xvfbPssKb` | {'int': 435} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 92} |
| `kind` | {'str': 92} |
| `source` | {'str': 92} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=435 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
