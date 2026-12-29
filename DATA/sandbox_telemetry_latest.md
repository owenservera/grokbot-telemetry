# sandbox_telemetry_parse — 2026-12-29 05:39:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1042150 lines=1490
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 672 |
| `process_role_sample` | 672 |
| `store_fuse_start` | 138 |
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
| `chromeBrowserPssKb` | {'int': 672} |
| `chromeGpuPssKb` | {'int': 672} |
| `chromeOtherPssKb` | {'int': 672} |
| `chromeProcesses` | {'int': 672} |
| `chromeProfiles` | {'int': 672} |
| `chromeRendererMaxPssKb` | {'int': 672} |
| `chromeRendererPssKb` | {'int': 672} |
| `chromeRenderers` | {'int': 672} |
| `chromeTabs` | {'int': 672} |
| `chromeTabsProbedProfiles` | {'int': 672} |
| `chromeUtilityPssKb` | {'int': 672} |
| `desktopPssKb` | {'int': 672} |
| `hostPssKb` | {'int': 672} |
| `initMode` | {'str': 672} |
| `kind` | {'str': 672} |
| `memAvailableKb` | {'int': 672} |
| `memTotalKb` | {'int': 672} |
| `memoryTuning` | {'bool': 672} |
| `otherPssKb` | {'int': 672} |
| `processes` | {'int': 672} |
| `pssFallbackProcesses` | {'int': 672} |
| `pssShmemKb` | {'int': 672} |
| `shmemKb` | {'int': 672} |
| `systemdProcesses` | {'int': 672} |
| `systemdPssKb` | {'int': 672} |
| `tmpfsDevShmKb` | {'int': 672} |
| `tmpfsOtherKb` | {'int': 672} |
| `tmpfsRunKb` | {'int': 672} |
| `tmpfsRunUserKb` | {'int': 672} |
| `tmpfsTailnetKb` | {'int': 672} |
| `tmpfsTotalUsedKb` | {'int': 672} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 672} |
| `boundedLogPssKb` | {'int': 672} |
| `boxNodeOtherPssKb` | {'int': 672} |
| `boxSystemPssKb` | {'int': 672} |
| `cookiePersistPssKb` | {'int': 672} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 672} |
| `desktopOtherPssKb` | {'int': 672} |
| `egressTunnelPssKb` | {'int': 672} |
| `execDaemonPrimaryPssKb` | {'int': 672} |
| `execDaemonWindowProcesses` | {'int': 672} |
| `execDaemonWindowPssKb` | {'int': 672} |
| `exitWatchPssKb` | {'int': 672} |
| `kind` | {'str': 672} |
| `memoryTuning` | {'bool': 672} |
| `memoryWatchPssKb` | {'int': 672} |
| `picomPssKb` | {'int': 672} |
| `playwrightServerPssKb` | {'int': 672} |
| `playwrightWorkerPssKb` | {'int': 672} |
| `sandHostPssKb` | {'int': 672} |
| `sessionSyncPssKb` | {'int': 672} |
| `storeFusePssKb` | {'int': 672} |
| `supervisorPssKb` | {'int': 672} |
| `systemdJournaldPssKb` | {'int': 672} |
| `systemdOtherPssKb` | {'int': 672} |
| `trustAnchorsPssKb` | {'int': 672} |
| `uaGovernorPssKb` | {'int': 672} |
| `unrecognizedNodeProcesses` | {'int': 672} |
| `unrecognizedNodePssKb` | {'int': 672} |
| `unrecognizedOtherPssKb` | {'int': 672} |
| `webBotAuthPssKb` | {'int': 672} |
| `websockifyPssKb` | {'int': 672} |
| `windowRouterPssKb` | {'int': 672} |
| `x11vncPssKb` | {'int': 672} |
| `xfcePanelPssKb` | {'int': 672} |
| `xfwm4PssKb` | {'int': 672} |
| `xvfbPssKb` | {'int': 672} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 138} |
| `kind` | {'str': 138} |
| `source` | {'str': 138} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=672 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
