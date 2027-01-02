# sandbox_telemetry_parse — 2027-01-02 03:39:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7159191 lines=10228
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4618 |
| `process_role_sample` | 4618 |
| `store_fuse_start` | 980 |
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
| `chromeBrowserPssKb` | {'int': 4618} |
| `chromeGpuPssKb` | {'int': 4618} |
| `chromeOtherPssKb` | {'int': 4618} |
| `chromeProcesses` | {'int': 4618} |
| `chromeProfiles` | {'int': 4618} |
| `chromeRendererMaxPssKb` | {'int': 4618} |
| `chromeRendererPssKb` | {'int': 4618} |
| `chromeRenderers` | {'int': 4618} |
| `chromeTabs` | {'int': 4618} |
| `chromeTabsProbedProfiles` | {'int': 4618} |
| `chromeUtilityPssKb` | {'int': 4618} |
| `desktopPssKb` | {'int': 4618} |
| `hostPssKb` | {'int': 4618} |
| `initMode` | {'str': 4618} |
| `kind` | {'str': 4618} |
| `memAvailableKb` | {'int': 4618} |
| `memTotalKb` | {'int': 4618} |
| `memoryTuning` | {'bool': 4618} |
| `otherPssKb` | {'int': 4618} |
| `processes` | {'int': 4618} |
| `pssFallbackProcesses` | {'int': 4618} |
| `pssShmemKb` | {'int': 4618} |
| `shmemKb` | {'int': 4618} |
| `systemdProcesses` | {'int': 4618} |
| `systemdPssKb` | {'int': 4618} |
| `tmpfsDevShmKb` | {'int': 4618} |
| `tmpfsOtherKb` | {'int': 4618} |
| `tmpfsRunKb` | {'int': 4618} |
| `tmpfsRunUserKb` | {'int': 4618} |
| `tmpfsTailnetKb` | {'int': 4618} |
| `tmpfsTotalUsedKb` | {'int': 4618} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4618} |
| `boundedLogPssKb` | {'int': 4618} |
| `boxNodeOtherPssKb` | {'int': 4618} |
| `boxSystemPssKb` | {'int': 4618} |
| `cookiePersistPssKb` | {'int': 4618} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4618} |
| `desktopOtherPssKb` | {'int': 4618} |
| `egressTunnelPssKb` | {'int': 4618} |
| `execDaemonPrimaryPssKb` | {'int': 4618} |
| `execDaemonWindowProcesses` | {'int': 4618} |
| `execDaemonWindowPssKb` | {'int': 4618} |
| `exitWatchPssKb` | {'int': 4618} |
| `kind` | {'str': 4618} |
| `memoryTuning` | {'bool': 4618} |
| `memoryWatchPssKb` | {'int': 4618} |
| `picomPssKb` | {'int': 4618} |
| `playwrightServerPssKb` | {'int': 4618} |
| `playwrightWorkerPssKb` | {'int': 4618} |
| `sandHostPssKb` | {'int': 4618} |
| `sessionSyncPssKb` | {'int': 4618} |
| `storeFusePssKb` | {'int': 4618} |
| `supervisorPssKb` | {'int': 4618} |
| `systemdJournaldPssKb` | {'int': 4618} |
| `systemdOtherPssKb` | {'int': 4618} |
| `trustAnchorsPssKb` | {'int': 4618} |
| `uaGovernorPssKb` | {'int': 4618} |
| `unrecognizedNodeProcesses` | {'int': 4618} |
| `unrecognizedNodePssKb` | {'int': 4618} |
| `unrecognizedOtherPssKb` | {'int': 4618} |
| `webBotAuthPssKb` | {'int': 4618} |
| `websockifyPssKb` | {'int': 4618} |
| `windowRouterPssKb` | {'int': 4618} |
| `x11vncPssKb` | {'int': 4618} |
| `xfcePanelPssKb` | {'int': 4618} |
| `xfwm4PssKb` | {'int': 4618} |
| `xvfbPssKb` | {'int': 4618} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 980} |
| `kind` | {'str': 980} |
| `source` | {'str': 980} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4618 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
