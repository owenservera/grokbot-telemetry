# sandbox_telemetry_parse — 2026-12-30 19:09:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3521538 lines=5004
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2273 |
| `process_role_sample` | 2273 |
| `store_fuse_start` | 450 |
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
| `chromeBrowserPssKb` | {'int': 2273} |
| `chromeGpuPssKb` | {'int': 2273} |
| `chromeOtherPssKb` | {'int': 2273} |
| `chromeProcesses` | {'int': 2273} |
| `chromeProfiles` | {'int': 2273} |
| `chromeRendererMaxPssKb` | {'int': 2273} |
| `chromeRendererPssKb` | {'int': 2273} |
| `chromeRenderers` | {'int': 2273} |
| `chromeTabs` | {'int': 2273} |
| `chromeTabsProbedProfiles` | {'int': 2273} |
| `chromeUtilityPssKb` | {'int': 2273} |
| `desktopPssKb` | {'int': 2273} |
| `hostPssKb` | {'int': 2273} |
| `initMode` | {'str': 2273} |
| `kind` | {'str': 2273} |
| `memAvailableKb` | {'int': 2273} |
| `memTotalKb` | {'int': 2273} |
| `memoryTuning` | {'bool': 2273} |
| `otherPssKb` | {'int': 2273} |
| `processes` | {'int': 2273} |
| `pssFallbackProcesses` | {'int': 2273} |
| `pssShmemKb` | {'int': 2273} |
| `shmemKb` | {'int': 2273} |
| `systemdProcesses` | {'int': 2273} |
| `systemdPssKb` | {'int': 2273} |
| `tmpfsDevShmKb` | {'int': 2273} |
| `tmpfsOtherKb` | {'int': 2273} |
| `tmpfsRunKb` | {'int': 2273} |
| `tmpfsRunUserKb` | {'int': 2273} |
| `tmpfsTailnetKb` | {'int': 2273} |
| `tmpfsTotalUsedKb` | {'int': 2273} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2273} |
| `boundedLogPssKb` | {'int': 2273} |
| `boxNodeOtherPssKb` | {'int': 2273} |
| `boxSystemPssKb` | {'int': 2273} |
| `cookiePersistPssKb` | {'int': 2273} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2273} |
| `desktopOtherPssKb` | {'int': 2273} |
| `egressTunnelPssKb` | {'int': 2273} |
| `execDaemonPrimaryPssKb` | {'int': 2273} |
| `execDaemonWindowProcesses` | {'int': 2273} |
| `execDaemonWindowPssKb` | {'int': 2273} |
| `exitWatchPssKb` | {'int': 2273} |
| `kind` | {'str': 2273} |
| `memoryTuning` | {'bool': 2273} |
| `memoryWatchPssKb` | {'int': 2273} |
| `picomPssKb` | {'int': 2273} |
| `playwrightServerPssKb` | {'int': 2273} |
| `playwrightWorkerPssKb` | {'int': 2273} |
| `sandHostPssKb` | {'int': 2273} |
| `sessionSyncPssKb` | {'int': 2273} |
| `storeFusePssKb` | {'int': 2273} |
| `supervisorPssKb` | {'int': 2273} |
| `systemdJournaldPssKb` | {'int': 2273} |
| `systemdOtherPssKb` | {'int': 2273} |
| `trustAnchorsPssKb` | {'int': 2273} |
| `uaGovernorPssKb` | {'int': 2273} |
| `unrecognizedNodeProcesses` | {'int': 2273} |
| `unrecognizedNodePssKb` | {'int': 2273} |
| `unrecognizedOtherPssKb` | {'int': 2273} |
| `webBotAuthPssKb` | {'int': 2273} |
| `websockifyPssKb` | {'int': 2273} |
| `windowRouterPssKb` | {'int': 2273} |
| `x11vncPssKb` | {'int': 2273} |
| `xfcePanelPssKb` | {'int': 2273} |
| `xfwm4PssKb` | {'int': 2273} |
| `xvfbPssKb` | {'int': 2273} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 450} |
| `kind` | {'str': 450} |
| `source` | {'str': 450} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2273 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
