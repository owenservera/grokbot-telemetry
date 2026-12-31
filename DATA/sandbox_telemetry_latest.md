# sandbox_telemetry_parse — 2026-12-31 14:28:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4783824 lines=6810
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3087 |
| `process_role_sample` | 3087 |
| `store_fuse_start` | 624 |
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
| `chromeBrowserPssKb` | {'int': 3087} |
| `chromeGpuPssKb` | {'int': 3087} |
| `chromeOtherPssKb` | {'int': 3087} |
| `chromeProcesses` | {'int': 3087} |
| `chromeProfiles` | {'int': 3087} |
| `chromeRendererMaxPssKb` | {'int': 3087} |
| `chromeRendererPssKb` | {'int': 3087} |
| `chromeRenderers` | {'int': 3087} |
| `chromeTabs` | {'int': 3087} |
| `chromeTabsProbedProfiles` | {'int': 3087} |
| `chromeUtilityPssKb` | {'int': 3087} |
| `desktopPssKb` | {'int': 3087} |
| `hostPssKb` | {'int': 3087} |
| `initMode` | {'str': 3087} |
| `kind` | {'str': 3087} |
| `memAvailableKb` | {'int': 3087} |
| `memTotalKb` | {'int': 3087} |
| `memoryTuning` | {'bool': 3087} |
| `otherPssKb` | {'int': 3087} |
| `processes` | {'int': 3087} |
| `pssFallbackProcesses` | {'int': 3087} |
| `pssShmemKb` | {'int': 3087} |
| `shmemKb` | {'int': 3087} |
| `systemdProcesses` | {'int': 3087} |
| `systemdPssKb` | {'int': 3087} |
| `tmpfsDevShmKb` | {'int': 3087} |
| `tmpfsOtherKb` | {'int': 3087} |
| `tmpfsRunKb` | {'int': 3087} |
| `tmpfsRunUserKb` | {'int': 3087} |
| `tmpfsTailnetKb` | {'int': 3087} |
| `tmpfsTotalUsedKb` | {'int': 3087} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3087} |
| `boundedLogPssKb` | {'int': 3087} |
| `boxNodeOtherPssKb` | {'int': 3087} |
| `boxSystemPssKb` | {'int': 3087} |
| `cookiePersistPssKb` | {'int': 3087} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3087} |
| `desktopOtherPssKb` | {'int': 3087} |
| `egressTunnelPssKb` | {'int': 3087} |
| `execDaemonPrimaryPssKb` | {'int': 3087} |
| `execDaemonWindowProcesses` | {'int': 3087} |
| `execDaemonWindowPssKb` | {'int': 3087} |
| `exitWatchPssKb` | {'int': 3087} |
| `kind` | {'str': 3087} |
| `memoryTuning` | {'bool': 3087} |
| `memoryWatchPssKb` | {'int': 3087} |
| `picomPssKb` | {'int': 3087} |
| `playwrightServerPssKb` | {'int': 3087} |
| `playwrightWorkerPssKb` | {'int': 3087} |
| `sandHostPssKb` | {'int': 3087} |
| `sessionSyncPssKb` | {'int': 3087} |
| `storeFusePssKb` | {'int': 3087} |
| `supervisorPssKb` | {'int': 3087} |
| `systemdJournaldPssKb` | {'int': 3087} |
| `systemdOtherPssKb` | {'int': 3087} |
| `trustAnchorsPssKb` | {'int': 3087} |
| `uaGovernorPssKb` | {'int': 3087} |
| `unrecognizedNodeProcesses` | {'int': 3087} |
| `unrecognizedNodePssKb` | {'int': 3087} |
| `unrecognizedOtherPssKb` | {'int': 3087} |
| `webBotAuthPssKb` | {'int': 3087} |
| `websockifyPssKb` | {'int': 3087} |
| `windowRouterPssKb` | {'int': 3087} |
| `x11vncPssKb` | {'int': 3087} |
| `xfcePanelPssKb` | {'int': 3087} |
| `xfwm4PssKb` | {'int': 3087} |
| `xvfbPssKb` | {'int': 3087} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 624} |
| `kind` | {'str': 624} |
| `source` | {'str': 624} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3087 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
