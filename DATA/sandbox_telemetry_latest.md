# sandbox_telemetry_parse — 2026-12-31 14:42:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4796329 lines=6829
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3095 |
| `process_role_sample` | 3095 |
| `store_fuse_start` | 627 |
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
| `chromeBrowserPssKb` | {'int': 3095} |
| `chromeGpuPssKb` | {'int': 3095} |
| `chromeOtherPssKb` | {'int': 3095} |
| `chromeProcesses` | {'int': 3095} |
| `chromeProfiles` | {'int': 3095} |
| `chromeRendererMaxPssKb` | {'int': 3095} |
| `chromeRendererPssKb` | {'int': 3095} |
| `chromeRenderers` | {'int': 3095} |
| `chromeTabs` | {'int': 3095} |
| `chromeTabsProbedProfiles` | {'int': 3095} |
| `chromeUtilityPssKb` | {'int': 3095} |
| `desktopPssKb` | {'int': 3095} |
| `hostPssKb` | {'int': 3095} |
| `initMode` | {'str': 3095} |
| `kind` | {'str': 3095} |
| `memAvailableKb` | {'int': 3095} |
| `memTotalKb` | {'int': 3095} |
| `memoryTuning` | {'bool': 3095} |
| `otherPssKb` | {'int': 3095} |
| `processes` | {'int': 3095} |
| `pssFallbackProcesses` | {'int': 3095} |
| `pssShmemKb` | {'int': 3095} |
| `shmemKb` | {'int': 3095} |
| `systemdProcesses` | {'int': 3095} |
| `systemdPssKb` | {'int': 3095} |
| `tmpfsDevShmKb` | {'int': 3095} |
| `tmpfsOtherKb` | {'int': 3095} |
| `tmpfsRunKb` | {'int': 3095} |
| `tmpfsRunUserKb` | {'int': 3095} |
| `tmpfsTailnetKb` | {'int': 3095} |
| `tmpfsTotalUsedKb` | {'int': 3095} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3095} |
| `boundedLogPssKb` | {'int': 3095} |
| `boxNodeOtherPssKb` | {'int': 3095} |
| `boxSystemPssKb` | {'int': 3095} |
| `cookiePersistPssKb` | {'int': 3095} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3095} |
| `desktopOtherPssKb` | {'int': 3095} |
| `egressTunnelPssKb` | {'int': 3095} |
| `execDaemonPrimaryPssKb` | {'int': 3095} |
| `execDaemonWindowProcesses` | {'int': 3095} |
| `execDaemonWindowPssKb` | {'int': 3095} |
| `exitWatchPssKb` | {'int': 3095} |
| `kind` | {'str': 3095} |
| `memoryTuning` | {'bool': 3095} |
| `memoryWatchPssKb` | {'int': 3095} |
| `picomPssKb` | {'int': 3095} |
| `playwrightServerPssKb` | {'int': 3095} |
| `playwrightWorkerPssKb` | {'int': 3095} |
| `sandHostPssKb` | {'int': 3095} |
| `sessionSyncPssKb` | {'int': 3095} |
| `storeFusePssKb` | {'int': 3095} |
| `supervisorPssKb` | {'int': 3095} |
| `systemdJournaldPssKb` | {'int': 3095} |
| `systemdOtherPssKb` | {'int': 3095} |
| `trustAnchorsPssKb` | {'int': 3095} |
| `uaGovernorPssKb` | {'int': 3095} |
| `unrecognizedNodeProcesses` | {'int': 3095} |
| `unrecognizedNodePssKb` | {'int': 3095} |
| `unrecognizedOtherPssKb` | {'int': 3095} |
| `webBotAuthPssKb` | {'int': 3095} |
| `websockifyPssKb` | {'int': 3095} |
| `windowRouterPssKb` | {'int': 3095} |
| `x11vncPssKb` | {'int': 3095} |
| `xfcePanelPssKb` | {'int': 3095} |
| `xfwm4PssKb` | {'int': 3095} |
| `xvfbPssKb` | {'int': 3095} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 627} |
| `kind` | {'str': 627} |
| `source` | {'str': 627} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3095 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
