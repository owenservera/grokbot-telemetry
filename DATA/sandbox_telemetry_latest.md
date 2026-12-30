# sandbox_telemetry_parse — 2026-12-30 21:49:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3704438 lines=5262
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2390 |
| `process_role_sample` | 2390 |
| `store_fuse_start` | 472 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2390} |
| `chromeGpuPssKb` | {'int': 2390} |
| `chromeOtherPssKb` | {'int': 2390} |
| `chromeProcesses` | {'int': 2390} |
| `chromeProfiles` | {'int': 2390} |
| `chromeRendererMaxPssKb` | {'int': 2390} |
| `chromeRendererPssKb` | {'int': 2390} |
| `chromeRenderers` | {'int': 2390} |
| `chromeTabs` | {'int': 2390} |
| `chromeTabsProbedProfiles` | {'int': 2390} |
| `chromeUtilityPssKb` | {'int': 2390} |
| `desktopPssKb` | {'int': 2390} |
| `hostPssKb` | {'int': 2390} |
| `initMode` | {'str': 2390} |
| `kind` | {'str': 2390} |
| `memAvailableKb` | {'int': 2390} |
| `memTotalKb` | {'int': 2390} |
| `memoryTuning` | {'bool': 2390} |
| `otherPssKb` | {'int': 2390} |
| `processes` | {'int': 2390} |
| `pssFallbackProcesses` | {'int': 2390} |
| `pssShmemKb` | {'int': 2390} |
| `shmemKb` | {'int': 2390} |
| `systemdProcesses` | {'int': 2390} |
| `systemdPssKb` | {'int': 2390} |
| `tmpfsDevShmKb` | {'int': 2390} |
| `tmpfsOtherKb` | {'int': 2390} |
| `tmpfsRunKb` | {'int': 2390} |
| `tmpfsRunUserKb` | {'int': 2390} |
| `tmpfsTailnetKb` | {'int': 2390} |
| `tmpfsTotalUsedKb` | {'int': 2390} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2390} |
| `boundedLogPssKb` | {'int': 2390} |
| `boxNodeOtherPssKb` | {'int': 2390} |
| `boxSystemPssKb` | {'int': 2390} |
| `cookiePersistPssKb` | {'int': 2390} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2390} |
| `desktopOtherPssKb` | {'int': 2390} |
| `egressTunnelPssKb` | {'int': 2390} |
| `execDaemonPrimaryPssKb` | {'int': 2390} |
| `execDaemonWindowProcesses` | {'int': 2390} |
| `execDaemonWindowPssKb` | {'int': 2390} |
| `exitWatchPssKb` | {'int': 2390} |
| `kind` | {'str': 2390} |
| `memoryTuning` | {'bool': 2390} |
| `memoryWatchPssKb` | {'int': 2390} |
| `picomPssKb` | {'int': 2390} |
| `playwrightServerPssKb` | {'int': 2390} |
| `playwrightWorkerPssKb` | {'int': 2390} |
| `sandHostPssKb` | {'int': 2390} |
| `sessionSyncPssKb` | {'int': 2390} |
| `storeFusePssKb` | {'int': 2390} |
| `supervisorPssKb` | {'int': 2390} |
| `systemdJournaldPssKb` | {'int': 2390} |
| `systemdOtherPssKb` | {'int': 2390} |
| `trustAnchorsPssKb` | {'int': 2390} |
| `uaGovernorPssKb` | {'int': 2390} |
| `unrecognizedNodeProcesses` | {'int': 2390} |
| `unrecognizedNodePssKb` | {'int': 2390} |
| `unrecognizedOtherPssKb` | {'int': 2390} |
| `webBotAuthPssKb` | {'int': 2390} |
| `websockifyPssKb` | {'int': 2390} |
| `windowRouterPssKb` | {'int': 2390} |
| `x11vncPssKb` | {'int': 2390} |
| `xfcePanelPssKb` | {'int': 2390} |
| `xfwm4PssKb` | {'int': 2390} |
| `xvfbPssKb` | {'int': 2390} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 472} |
| `kind` | {'str': 472} |
| `source` | {'str': 472} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2390 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
