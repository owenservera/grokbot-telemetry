# sandbox_telemetry_parse — 2026-12-30 21:03:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3642567 lines=5177
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2351 |
| `process_role_sample` | 2351 |
| `store_fuse_start` | 465 |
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
| `chromeBrowserPssKb` | {'int': 2351} |
| `chromeGpuPssKb` | {'int': 2351} |
| `chromeOtherPssKb` | {'int': 2351} |
| `chromeProcesses` | {'int': 2351} |
| `chromeProfiles` | {'int': 2351} |
| `chromeRendererMaxPssKb` | {'int': 2351} |
| `chromeRendererPssKb` | {'int': 2351} |
| `chromeRenderers` | {'int': 2351} |
| `chromeTabs` | {'int': 2351} |
| `chromeTabsProbedProfiles` | {'int': 2351} |
| `chromeUtilityPssKb` | {'int': 2351} |
| `desktopPssKb` | {'int': 2351} |
| `hostPssKb` | {'int': 2351} |
| `initMode` | {'str': 2351} |
| `kind` | {'str': 2351} |
| `memAvailableKb` | {'int': 2351} |
| `memTotalKb` | {'int': 2351} |
| `memoryTuning` | {'bool': 2351} |
| `otherPssKb` | {'int': 2351} |
| `processes` | {'int': 2351} |
| `pssFallbackProcesses` | {'int': 2351} |
| `pssShmemKb` | {'int': 2351} |
| `shmemKb` | {'int': 2351} |
| `systemdProcesses` | {'int': 2351} |
| `systemdPssKb` | {'int': 2351} |
| `tmpfsDevShmKb` | {'int': 2351} |
| `tmpfsOtherKb` | {'int': 2351} |
| `tmpfsRunKb` | {'int': 2351} |
| `tmpfsRunUserKb` | {'int': 2351} |
| `tmpfsTailnetKb` | {'int': 2351} |
| `tmpfsTotalUsedKb` | {'int': 2351} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2351} |
| `boundedLogPssKb` | {'int': 2351} |
| `boxNodeOtherPssKb` | {'int': 2351} |
| `boxSystemPssKb` | {'int': 2351} |
| `cookiePersistPssKb` | {'int': 2351} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2351} |
| `desktopOtherPssKb` | {'int': 2351} |
| `egressTunnelPssKb` | {'int': 2351} |
| `execDaemonPrimaryPssKb` | {'int': 2351} |
| `execDaemonWindowProcesses` | {'int': 2351} |
| `execDaemonWindowPssKb` | {'int': 2351} |
| `exitWatchPssKb` | {'int': 2351} |
| `kind` | {'str': 2351} |
| `memoryTuning` | {'bool': 2351} |
| `memoryWatchPssKb` | {'int': 2351} |
| `picomPssKb` | {'int': 2351} |
| `playwrightServerPssKb` | {'int': 2351} |
| `playwrightWorkerPssKb` | {'int': 2351} |
| `sandHostPssKb` | {'int': 2351} |
| `sessionSyncPssKb` | {'int': 2351} |
| `storeFusePssKb` | {'int': 2351} |
| `supervisorPssKb` | {'int': 2351} |
| `systemdJournaldPssKb` | {'int': 2351} |
| `systemdOtherPssKb` | {'int': 2351} |
| `trustAnchorsPssKb` | {'int': 2351} |
| `uaGovernorPssKb` | {'int': 2351} |
| `unrecognizedNodeProcesses` | {'int': 2351} |
| `unrecognizedNodePssKb` | {'int': 2351} |
| `unrecognizedOtherPssKb` | {'int': 2351} |
| `webBotAuthPssKb` | {'int': 2351} |
| `websockifyPssKb` | {'int': 2351} |
| `windowRouterPssKb` | {'int': 2351} |
| `x11vncPssKb` | {'int': 2351} |
| `xfcePanelPssKb` | {'int': 2351} |
| `xfwm4PssKb` | {'int': 2351} |
| `xvfbPssKb` | {'int': 2351} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 465} |
| `kind` | {'str': 465} |
| `source` | {'str': 465} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2351 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
