# sandbox_telemetry_parse — 2026-12-30 18:07:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3453308 lines=4906
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2229 |
| `process_role_sample` | 2229 |
| `store_fuse_start` | 440 |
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
| `chromeBrowserPssKb` | {'int': 2229} |
| `chromeGpuPssKb` | {'int': 2229} |
| `chromeOtherPssKb` | {'int': 2229} |
| `chromeProcesses` | {'int': 2229} |
| `chromeProfiles` | {'int': 2229} |
| `chromeRendererMaxPssKb` | {'int': 2229} |
| `chromeRendererPssKb` | {'int': 2229} |
| `chromeRenderers` | {'int': 2229} |
| `chromeTabs` | {'int': 2229} |
| `chromeTabsProbedProfiles` | {'int': 2229} |
| `chromeUtilityPssKb` | {'int': 2229} |
| `desktopPssKb` | {'int': 2229} |
| `hostPssKb` | {'int': 2229} |
| `initMode` | {'str': 2229} |
| `kind` | {'str': 2229} |
| `memAvailableKb` | {'int': 2229} |
| `memTotalKb` | {'int': 2229} |
| `memoryTuning` | {'bool': 2229} |
| `otherPssKb` | {'int': 2229} |
| `processes` | {'int': 2229} |
| `pssFallbackProcesses` | {'int': 2229} |
| `pssShmemKb` | {'int': 2229} |
| `shmemKb` | {'int': 2229} |
| `systemdProcesses` | {'int': 2229} |
| `systemdPssKb` | {'int': 2229} |
| `tmpfsDevShmKb` | {'int': 2229} |
| `tmpfsOtherKb` | {'int': 2229} |
| `tmpfsRunKb` | {'int': 2229} |
| `tmpfsRunUserKb` | {'int': 2229} |
| `tmpfsTailnetKb` | {'int': 2229} |
| `tmpfsTotalUsedKb` | {'int': 2229} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2229} |
| `boundedLogPssKb` | {'int': 2229} |
| `boxNodeOtherPssKb` | {'int': 2229} |
| `boxSystemPssKb` | {'int': 2229} |
| `cookiePersistPssKb` | {'int': 2229} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2229} |
| `desktopOtherPssKb` | {'int': 2229} |
| `egressTunnelPssKb` | {'int': 2229} |
| `execDaemonPrimaryPssKb` | {'int': 2229} |
| `execDaemonWindowProcesses` | {'int': 2229} |
| `execDaemonWindowPssKb` | {'int': 2229} |
| `exitWatchPssKb` | {'int': 2229} |
| `kind` | {'str': 2229} |
| `memoryTuning` | {'bool': 2229} |
| `memoryWatchPssKb` | {'int': 2229} |
| `picomPssKb` | {'int': 2229} |
| `playwrightServerPssKb` | {'int': 2229} |
| `playwrightWorkerPssKb` | {'int': 2229} |
| `sandHostPssKb` | {'int': 2229} |
| `sessionSyncPssKb` | {'int': 2229} |
| `storeFusePssKb` | {'int': 2229} |
| `supervisorPssKb` | {'int': 2229} |
| `systemdJournaldPssKb` | {'int': 2229} |
| `systemdOtherPssKb` | {'int': 2229} |
| `trustAnchorsPssKb` | {'int': 2229} |
| `uaGovernorPssKb` | {'int': 2229} |
| `unrecognizedNodeProcesses` | {'int': 2229} |
| `unrecognizedNodePssKb` | {'int': 2229} |
| `unrecognizedOtherPssKb` | {'int': 2229} |
| `webBotAuthPssKb` | {'int': 2229} |
| `websockifyPssKb` | {'int': 2229} |
| `windowRouterPssKb` | {'int': 2229} |
| `x11vncPssKb` | {'int': 2229} |
| `xfcePanelPssKb` | {'int': 2229} |
| `xfwm4PssKb` | {'int': 2229} |
| `xvfbPssKb` | {'int': 2229} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 440} |
| `kind` | {'str': 440} |
| `source` | {'str': 440} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2229 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
