# sandbox_telemetry_parse — 2026-12-30 10:22:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2960148 lines=4200
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1911 |
| `process_role_sample` | 1911 |
| `store_fuse_start` | 370 |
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
| `chromeBrowserPssKb` | {'int': 1911} |
| `chromeGpuPssKb` | {'int': 1911} |
| `chromeOtherPssKb` | {'int': 1911} |
| `chromeProcesses` | {'int': 1911} |
| `chromeProfiles` | {'int': 1911} |
| `chromeRendererMaxPssKb` | {'int': 1911} |
| `chromeRendererPssKb` | {'int': 1911} |
| `chromeRenderers` | {'int': 1911} |
| `chromeTabs` | {'int': 1911} |
| `chromeTabsProbedProfiles` | {'int': 1911} |
| `chromeUtilityPssKb` | {'int': 1911} |
| `desktopPssKb` | {'int': 1911} |
| `hostPssKb` | {'int': 1911} |
| `initMode` | {'str': 1911} |
| `kind` | {'str': 1911} |
| `memAvailableKb` | {'int': 1911} |
| `memTotalKb` | {'int': 1911} |
| `memoryTuning` | {'bool': 1911} |
| `otherPssKb` | {'int': 1911} |
| `processes` | {'int': 1911} |
| `pssFallbackProcesses` | {'int': 1911} |
| `pssShmemKb` | {'int': 1911} |
| `shmemKb` | {'int': 1911} |
| `systemdProcesses` | {'int': 1911} |
| `systemdPssKb` | {'int': 1911} |
| `tmpfsDevShmKb` | {'int': 1911} |
| `tmpfsOtherKb` | {'int': 1911} |
| `tmpfsRunKb` | {'int': 1911} |
| `tmpfsRunUserKb` | {'int': 1911} |
| `tmpfsTailnetKb` | {'int': 1911} |
| `tmpfsTotalUsedKb` | {'int': 1911} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1911} |
| `boundedLogPssKb` | {'int': 1911} |
| `boxNodeOtherPssKb` | {'int': 1911} |
| `boxSystemPssKb` | {'int': 1911} |
| `cookiePersistPssKb` | {'int': 1911} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1911} |
| `desktopOtherPssKb` | {'int': 1911} |
| `egressTunnelPssKb` | {'int': 1911} |
| `execDaemonPrimaryPssKb` | {'int': 1911} |
| `execDaemonWindowProcesses` | {'int': 1911} |
| `execDaemonWindowPssKb` | {'int': 1911} |
| `exitWatchPssKb` | {'int': 1911} |
| `kind` | {'str': 1911} |
| `memoryTuning` | {'bool': 1911} |
| `memoryWatchPssKb` | {'int': 1911} |
| `picomPssKb` | {'int': 1911} |
| `playwrightServerPssKb` | {'int': 1911} |
| `playwrightWorkerPssKb` | {'int': 1911} |
| `sandHostPssKb` | {'int': 1911} |
| `sessionSyncPssKb` | {'int': 1911} |
| `storeFusePssKb` | {'int': 1911} |
| `supervisorPssKb` | {'int': 1911} |
| `systemdJournaldPssKb` | {'int': 1911} |
| `systemdOtherPssKb` | {'int': 1911} |
| `trustAnchorsPssKb` | {'int': 1911} |
| `uaGovernorPssKb` | {'int': 1911} |
| `unrecognizedNodeProcesses` | {'int': 1911} |
| `unrecognizedNodePssKb` | {'int': 1911} |
| `unrecognizedOtherPssKb` | {'int': 1911} |
| `webBotAuthPssKb` | {'int': 1911} |
| `websockifyPssKb` | {'int': 1911} |
| `windowRouterPssKb` | {'int': 1911} |
| `x11vncPssKb` | {'int': 1911} |
| `xfcePanelPssKb` | {'int': 1911} |
| `xfwm4PssKb` | {'int': 1911} |
| `xvfbPssKb` | {'int': 1911} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 370} |
| `kind` | {'str': 370} |
| `source` | {'str': 370} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1911 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
