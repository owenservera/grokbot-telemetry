# sandbox_telemetry_parse — 2026-12-29 23:28:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2226214 lines=3162
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1437 |
| `process_role_sample` | 1437 |
| `store_fuse_start` | 280 |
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
| `chromeBrowserPssKb` | {'int': 1437} |
| `chromeGpuPssKb` | {'int': 1437} |
| `chromeOtherPssKb` | {'int': 1437} |
| `chromeProcesses` | {'int': 1437} |
| `chromeProfiles` | {'int': 1437} |
| `chromeRendererMaxPssKb` | {'int': 1437} |
| `chromeRendererPssKb` | {'int': 1437} |
| `chromeRenderers` | {'int': 1437} |
| `chromeTabs` | {'int': 1437} |
| `chromeTabsProbedProfiles` | {'int': 1437} |
| `chromeUtilityPssKb` | {'int': 1437} |
| `desktopPssKb` | {'int': 1437} |
| `hostPssKb` | {'int': 1437} |
| `initMode` | {'str': 1437} |
| `kind` | {'str': 1437} |
| `memAvailableKb` | {'int': 1437} |
| `memTotalKb` | {'int': 1437} |
| `memoryTuning` | {'bool': 1437} |
| `otherPssKb` | {'int': 1437} |
| `processes` | {'int': 1437} |
| `pssFallbackProcesses` | {'int': 1437} |
| `pssShmemKb` | {'int': 1437} |
| `shmemKb` | {'int': 1437} |
| `systemdProcesses` | {'int': 1437} |
| `systemdPssKb` | {'int': 1437} |
| `tmpfsDevShmKb` | {'int': 1437} |
| `tmpfsOtherKb` | {'int': 1437} |
| `tmpfsRunKb` | {'int': 1437} |
| `tmpfsRunUserKb` | {'int': 1437} |
| `tmpfsTailnetKb` | {'int': 1437} |
| `tmpfsTotalUsedKb` | {'int': 1437} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1437} |
| `boundedLogPssKb` | {'int': 1437} |
| `boxNodeOtherPssKb` | {'int': 1437} |
| `boxSystemPssKb` | {'int': 1437} |
| `cookiePersistPssKb` | {'int': 1437} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1437} |
| `desktopOtherPssKb` | {'int': 1437} |
| `egressTunnelPssKb` | {'int': 1437} |
| `execDaemonPrimaryPssKb` | {'int': 1437} |
| `execDaemonWindowProcesses` | {'int': 1437} |
| `execDaemonWindowPssKb` | {'int': 1437} |
| `exitWatchPssKb` | {'int': 1437} |
| `kind` | {'str': 1437} |
| `memoryTuning` | {'bool': 1437} |
| `memoryWatchPssKb` | {'int': 1437} |
| `picomPssKb` | {'int': 1437} |
| `playwrightServerPssKb` | {'int': 1437} |
| `playwrightWorkerPssKb` | {'int': 1437} |
| `sandHostPssKb` | {'int': 1437} |
| `sessionSyncPssKb` | {'int': 1437} |
| `storeFusePssKb` | {'int': 1437} |
| `supervisorPssKb` | {'int': 1437} |
| `systemdJournaldPssKb` | {'int': 1437} |
| `systemdOtherPssKb` | {'int': 1437} |
| `trustAnchorsPssKb` | {'int': 1437} |
| `uaGovernorPssKb` | {'int': 1437} |
| `unrecognizedNodeProcesses` | {'int': 1437} |
| `unrecognizedNodePssKb` | {'int': 1437} |
| `unrecognizedOtherPssKb` | {'int': 1437} |
| `webBotAuthPssKb` | {'int': 1437} |
| `websockifyPssKb` | {'int': 1437} |
| `windowRouterPssKb` | {'int': 1437} |
| `x11vncPssKb` | {'int': 1437} |
| `xfcePanelPssKb` | {'int': 1437} |
| `xfwm4PssKb` | {'int': 1437} |
| `xvfbPssKb` | {'int': 1437} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 280} |
| `kind` | {'str': 280} |
| `source` | {'str': 280} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1437 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
