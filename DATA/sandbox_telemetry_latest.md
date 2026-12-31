# sandbox_telemetry_parse — 2026-12-31 01:26:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3938750 lines=5601
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2542 |
| `process_role_sample` | 2542 |
| `store_fuse_start` | 505 |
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
| `chromeBrowserPssKb` | {'int': 2542} |
| `chromeGpuPssKb` | {'int': 2542} |
| `chromeOtherPssKb` | {'int': 2542} |
| `chromeProcesses` | {'int': 2542} |
| `chromeProfiles` | {'int': 2542} |
| `chromeRendererMaxPssKb` | {'int': 2542} |
| `chromeRendererPssKb` | {'int': 2542} |
| `chromeRenderers` | {'int': 2542} |
| `chromeTabs` | {'int': 2542} |
| `chromeTabsProbedProfiles` | {'int': 2542} |
| `chromeUtilityPssKb` | {'int': 2542} |
| `desktopPssKb` | {'int': 2542} |
| `hostPssKb` | {'int': 2542} |
| `initMode` | {'str': 2542} |
| `kind` | {'str': 2542} |
| `memAvailableKb` | {'int': 2542} |
| `memTotalKb` | {'int': 2542} |
| `memoryTuning` | {'bool': 2542} |
| `otherPssKb` | {'int': 2542} |
| `processes` | {'int': 2542} |
| `pssFallbackProcesses` | {'int': 2542} |
| `pssShmemKb` | {'int': 2542} |
| `shmemKb` | {'int': 2542} |
| `systemdProcesses` | {'int': 2542} |
| `systemdPssKb` | {'int': 2542} |
| `tmpfsDevShmKb` | {'int': 2542} |
| `tmpfsOtherKb` | {'int': 2542} |
| `tmpfsRunKb` | {'int': 2542} |
| `tmpfsRunUserKb` | {'int': 2542} |
| `tmpfsTailnetKb` | {'int': 2542} |
| `tmpfsTotalUsedKb` | {'int': 2542} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2542} |
| `boundedLogPssKb` | {'int': 2542} |
| `boxNodeOtherPssKb` | {'int': 2542} |
| `boxSystemPssKb` | {'int': 2542} |
| `cookiePersistPssKb` | {'int': 2542} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2542} |
| `desktopOtherPssKb` | {'int': 2542} |
| `egressTunnelPssKb` | {'int': 2542} |
| `execDaemonPrimaryPssKb` | {'int': 2542} |
| `execDaemonWindowProcesses` | {'int': 2542} |
| `execDaemonWindowPssKb` | {'int': 2542} |
| `exitWatchPssKb` | {'int': 2542} |
| `kind` | {'str': 2542} |
| `memoryTuning` | {'bool': 2542} |
| `memoryWatchPssKb` | {'int': 2542} |
| `picomPssKb` | {'int': 2542} |
| `playwrightServerPssKb` | {'int': 2542} |
| `playwrightWorkerPssKb` | {'int': 2542} |
| `sandHostPssKb` | {'int': 2542} |
| `sessionSyncPssKb` | {'int': 2542} |
| `storeFusePssKb` | {'int': 2542} |
| `supervisorPssKb` | {'int': 2542} |
| `systemdJournaldPssKb` | {'int': 2542} |
| `systemdOtherPssKb` | {'int': 2542} |
| `trustAnchorsPssKb` | {'int': 2542} |
| `uaGovernorPssKb` | {'int': 2542} |
| `unrecognizedNodeProcesses` | {'int': 2542} |
| `unrecognizedNodePssKb` | {'int': 2542} |
| `unrecognizedOtherPssKb` | {'int': 2542} |
| `webBotAuthPssKb` | {'int': 2542} |
| `websockifyPssKb` | {'int': 2542} |
| `windowRouterPssKb` | {'int': 2542} |
| `x11vncPssKb` | {'int': 2542} |
| `xfcePanelPssKb` | {'int': 2542} |
| `xfwm4PssKb` | {'int': 2542} |
| `xvfbPssKb` | {'int': 2542} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 505} |
| `kind` | {'str': 505} |
| `source` | {'str': 505} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2542 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
