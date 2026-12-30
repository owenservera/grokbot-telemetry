# sandbox_telemetry_parse — 2026-12-30 18:42:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3490495 lines=4959
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2253 |
| `process_role_sample` | 2253 |
| `store_fuse_start` | 445 |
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
| `chromeBrowserPssKb` | {'int': 2253} |
| `chromeGpuPssKb` | {'int': 2253} |
| `chromeOtherPssKb` | {'int': 2253} |
| `chromeProcesses` | {'int': 2253} |
| `chromeProfiles` | {'int': 2253} |
| `chromeRendererMaxPssKb` | {'int': 2253} |
| `chromeRendererPssKb` | {'int': 2253} |
| `chromeRenderers` | {'int': 2253} |
| `chromeTabs` | {'int': 2253} |
| `chromeTabsProbedProfiles` | {'int': 2253} |
| `chromeUtilityPssKb` | {'int': 2253} |
| `desktopPssKb` | {'int': 2253} |
| `hostPssKb` | {'int': 2253} |
| `initMode` | {'str': 2253} |
| `kind` | {'str': 2253} |
| `memAvailableKb` | {'int': 2253} |
| `memTotalKb` | {'int': 2253} |
| `memoryTuning` | {'bool': 2253} |
| `otherPssKb` | {'int': 2253} |
| `processes` | {'int': 2253} |
| `pssFallbackProcesses` | {'int': 2253} |
| `pssShmemKb` | {'int': 2253} |
| `shmemKb` | {'int': 2253} |
| `systemdProcesses` | {'int': 2253} |
| `systemdPssKb` | {'int': 2253} |
| `tmpfsDevShmKb` | {'int': 2253} |
| `tmpfsOtherKb` | {'int': 2253} |
| `tmpfsRunKb` | {'int': 2253} |
| `tmpfsRunUserKb` | {'int': 2253} |
| `tmpfsTailnetKb` | {'int': 2253} |
| `tmpfsTotalUsedKb` | {'int': 2253} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2253} |
| `boundedLogPssKb` | {'int': 2253} |
| `boxNodeOtherPssKb` | {'int': 2253} |
| `boxSystemPssKb` | {'int': 2253} |
| `cookiePersistPssKb` | {'int': 2253} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2253} |
| `desktopOtherPssKb` | {'int': 2253} |
| `egressTunnelPssKb` | {'int': 2253} |
| `execDaemonPrimaryPssKb` | {'int': 2253} |
| `execDaemonWindowProcesses` | {'int': 2253} |
| `execDaemonWindowPssKb` | {'int': 2253} |
| `exitWatchPssKb` | {'int': 2253} |
| `kind` | {'str': 2253} |
| `memoryTuning` | {'bool': 2253} |
| `memoryWatchPssKb` | {'int': 2253} |
| `picomPssKb` | {'int': 2253} |
| `playwrightServerPssKb` | {'int': 2253} |
| `playwrightWorkerPssKb` | {'int': 2253} |
| `sandHostPssKb` | {'int': 2253} |
| `sessionSyncPssKb` | {'int': 2253} |
| `storeFusePssKb` | {'int': 2253} |
| `supervisorPssKb` | {'int': 2253} |
| `systemdJournaldPssKb` | {'int': 2253} |
| `systemdOtherPssKb` | {'int': 2253} |
| `trustAnchorsPssKb` | {'int': 2253} |
| `uaGovernorPssKb` | {'int': 2253} |
| `unrecognizedNodeProcesses` | {'int': 2253} |
| `unrecognizedNodePssKb` | {'int': 2253} |
| `unrecognizedOtherPssKb` | {'int': 2253} |
| `webBotAuthPssKb` | {'int': 2253} |
| `websockifyPssKb` | {'int': 2253} |
| `windowRouterPssKb` | {'int': 2253} |
| `x11vncPssKb` | {'int': 2253} |
| `xfcePanelPssKb` | {'int': 2253} |
| `xfwm4PssKb` | {'int': 2253} |
| `xvfbPssKb` | {'int': 2253} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 445} |
| `kind` | {'str': 445} |
| `source` | {'str': 445} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2253 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
