# sandbox_telemetry_parse — 2026-12-30 13:59:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3194342 lines=4535
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2062 |
| `process_role_sample` | 2062 |
| `store_fuse_start` | 403 |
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
| `chromeBrowserPssKb` | {'int': 2062} |
| `chromeGpuPssKb` | {'int': 2062} |
| `chromeOtherPssKb` | {'int': 2062} |
| `chromeProcesses` | {'int': 2062} |
| `chromeProfiles` | {'int': 2062} |
| `chromeRendererMaxPssKb` | {'int': 2062} |
| `chromeRendererPssKb` | {'int': 2062} |
| `chromeRenderers` | {'int': 2062} |
| `chromeTabs` | {'int': 2062} |
| `chromeTabsProbedProfiles` | {'int': 2062} |
| `chromeUtilityPssKb` | {'int': 2062} |
| `desktopPssKb` | {'int': 2062} |
| `hostPssKb` | {'int': 2062} |
| `initMode` | {'str': 2062} |
| `kind` | {'str': 2062} |
| `memAvailableKb` | {'int': 2062} |
| `memTotalKb` | {'int': 2062} |
| `memoryTuning` | {'bool': 2062} |
| `otherPssKb` | {'int': 2062} |
| `processes` | {'int': 2062} |
| `pssFallbackProcesses` | {'int': 2062} |
| `pssShmemKb` | {'int': 2062} |
| `shmemKb` | {'int': 2062} |
| `systemdProcesses` | {'int': 2062} |
| `systemdPssKb` | {'int': 2062} |
| `tmpfsDevShmKb` | {'int': 2062} |
| `tmpfsOtherKb` | {'int': 2062} |
| `tmpfsRunKb` | {'int': 2062} |
| `tmpfsRunUserKb` | {'int': 2062} |
| `tmpfsTailnetKb` | {'int': 2062} |
| `tmpfsTotalUsedKb` | {'int': 2062} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2062} |
| `boundedLogPssKb` | {'int': 2062} |
| `boxNodeOtherPssKb` | {'int': 2062} |
| `boxSystemPssKb` | {'int': 2062} |
| `cookiePersistPssKb` | {'int': 2062} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2062} |
| `desktopOtherPssKb` | {'int': 2062} |
| `egressTunnelPssKb` | {'int': 2062} |
| `execDaemonPrimaryPssKb` | {'int': 2062} |
| `execDaemonWindowProcesses` | {'int': 2062} |
| `execDaemonWindowPssKb` | {'int': 2062} |
| `exitWatchPssKb` | {'int': 2062} |
| `kind` | {'str': 2062} |
| `memoryTuning` | {'bool': 2062} |
| `memoryWatchPssKb` | {'int': 2062} |
| `picomPssKb` | {'int': 2062} |
| `playwrightServerPssKb` | {'int': 2062} |
| `playwrightWorkerPssKb` | {'int': 2062} |
| `sandHostPssKb` | {'int': 2062} |
| `sessionSyncPssKb` | {'int': 2062} |
| `storeFusePssKb` | {'int': 2062} |
| `supervisorPssKb` | {'int': 2062} |
| `systemdJournaldPssKb` | {'int': 2062} |
| `systemdOtherPssKb` | {'int': 2062} |
| `trustAnchorsPssKb` | {'int': 2062} |
| `uaGovernorPssKb` | {'int': 2062} |
| `unrecognizedNodeProcesses` | {'int': 2062} |
| `unrecognizedNodePssKb` | {'int': 2062} |
| `unrecognizedOtherPssKb` | {'int': 2062} |
| `webBotAuthPssKb` | {'int': 2062} |
| `websockifyPssKb` | {'int': 2062} |
| `windowRouterPssKb` | {'int': 2062} |
| `x11vncPssKb` | {'int': 2062} |
| `xfcePanelPssKb` | {'int': 2062} |
| `xfwm4PssKb` | {'int': 2062} |
| `xvfbPssKb` | {'int': 2062} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 403} |
| `kind` | {'str': 403} |
| `source` | {'str': 403} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2062 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
