# sandbox_telemetry_parse — 2026-12-31 23:17:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5327612 lines=7602
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3437 |
| `process_role_sample` | 3437 |
| `store_fuse_start` | 716 |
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
| `chromeBrowserPssKb` | {'int': 3437} |
| `chromeGpuPssKb` | {'int': 3437} |
| `chromeOtherPssKb` | {'int': 3437} |
| `chromeProcesses` | {'int': 3437} |
| `chromeProfiles` | {'int': 3437} |
| `chromeRendererMaxPssKb` | {'int': 3437} |
| `chromeRendererPssKb` | {'int': 3437} |
| `chromeRenderers` | {'int': 3437} |
| `chromeTabs` | {'int': 3437} |
| `chromeTabsProbedProfiles` | {'int': 3437} |
| `chromeUtilityPssKb` | {'int': 3437} |
| `desktopPssKb` | {'int': 3437} |
| `hostPssKb` | {'int': 3437} |
| `initMode` | {'str': 3437} |
| `kind` | {'str': 3437} |
| `memAvailableKb` | {'int': 3437} |
| `memTotalKb` | {'int': 3437} |
| `memoryTuning` | {'bool': 3437} |
| `otherPssKb` | {'int': 3437} |
| `processes` | {'int': 3437} |
| `pssFallbackProcesses` | {'int': 3437} |
| `pssShmemKb` | {'int': 3437} |
| `shmemKb` | {'int': 3437} |
| `systemdProcesses` | {'int': 3437} |
| `systemdPssKb` | {'int': 3437} |
| `tmpfsDevShmKb` | {'int': 3437} |
| `tmpfsOtherKb` | {'int': 3437} |
| `tmpfsRunKb` | {'int': 3437} |
| `tmpfsRunUserKb` | {'int': 3437} |
| `tmpfsTailnetKb` | {'int': 3437} |
| `tmpfsTotalUsedKb` | {'int': 3437} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3437} |
| `boundedLogPssKb` | {'int': 3437} |
| `boxNodeOtherPssKb` | {'int': 3437} |
| `boxSystemPssKb` | {'int': 3437} |
| `cookiePersistPssKb` | {'int': 3437} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3437} |
| `desktopOtherPssKb` | {'int': 3437} |
| `egressTunnelPssKb` | {'int': 3437} |
| `execDaemonPrimaryPssKb` | {'int': 3437} |
| `execDaemonWindowProcesses` | {'int': 3437} |
| `execDaemonWindowPssKb` | {'int': 3437} |
| `exitWatchPssKb` | {'int': 3437} |
| `kind` | {'str': 3437} |
| `memoryTuning` | {'bool': 3437} |
| `memoryWatchPssKb` | {'int': 3437} |
| `picomPssKb` | {'int': 3437} |
| `playwrightServerPssKb` | {'int': 3437} |
| `playwrightWorkerPssKb` | {'int': 3437} |
| `sandHostPssKb` | {'int': 3437} |
| `sessionSyncPssKb` | {'int': 3437} |
| `storeFusePssKb` | {'int': 3437} |
| `supervisorPssKb` | {'int': 3437} |
| `systemdJournaldPssKb` | {'int': 3437} |
| `systemdOtherPssKb` | {'int': 3437} |
| `trustAnchorsPssKb` | {'int': 3437} |
| `uaGovernorPssKb` | {'int': 3437} |
| `unrecognizedNodeProcesses` | {'int': 3437} |
| `unrecognizedNodePssKb` | {'int': 3437} |
| `unrecognizedOtherPssKb` | {'int': 3437} |
| `webBotAuthPssKb` | {'int': 3437} |
| `websockifyPssKb` | {'int': 3437} |
| `windowRouterPssKb` | {'int': 3437} |
| `x11vncPssKb` | {'int': 3437} |
| `xfcePanelPssKb` | {'int': 3437} |
| `xfwm4PssKb` | {'int': 3437} |
| `xvfbPssKb` | {'int': 3437} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 716} |
| `kind` | {'str': 716} |
| `source` | {'str': 716} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3437 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
