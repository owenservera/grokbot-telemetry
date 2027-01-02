# sandbox_telemetry_parse — 2027-01-02 11:16:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7661436 lines=10944
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4942 |
| `process_role_sample` | 4942 |
| `store_fuse_start` | 1048 |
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
| `chromeBrowserPssKb` | {'int': 4942} |
| `chromeGpuPssKb` | {'int': 4942} |
| `chromeOtherPssKb` | {'int': 4942} |
| `chromeProcesses` | {'int': 4942} |
| `chromeProfiles` | {'int': 4942} |
| `chromeRendererMaxPssKb` | {'int': 4942} |
| `chromeRendererPssKb` | {'int': 4942} |
| `chromeRenderers` | {'int': 4942} |
| `chromeTabs` | {'int': 4942} |
| `chromeTabsProbedProfiles` | {'int': 4942} |
| `chromeUtilityPssKb` | {'int': 4942} |
| `desktopPssKb` | {'int': 4942} |
| `hostPssKb` | {'int': 4942} |
| `initMode` | {'str': 4942} |
| `kind` | {'str': 4942} |
| `memAvailableKb` | {'int': 4942} |
| `memTotalKb` | {'int': 4942} |
| `memoryTuning` | {'bool': 4942} |
| `otherPssKb` | {'int': 4942} |
| `processes` | {'int': 4942} |
| `pssFallbackProcesses` | {'int': 4942} |
| `pssShmemKb` | {'int': 4942} |
| `shmemKb` | {'int': 4942} |
| `systemdProcesses` | {'int': 4942} |
| `systemdPssKb` | {'int': 4942} |
| `tmpfsDevShmKb` | {'int': 4942} |
| `tmpfsOtherKb` | {'int': 4942} |
| `tmpfsRunKb` | {'int': 4942} |
| `tmpfsRunUserKb` | {'int': 4942} |
| `tmpfsTailnetKb` | {'int': 4942} |
| `tmpfsTotalUsedKb` | {'int': 4942} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4942} |
| `boundedLogPssKb` | {'int': 4942} |
| `boxNodeOtherPssKb` | {'int': 4942} |
| `boxSystemPssKb` | {'int': 4942} |
| `cookiePersistPssKb` | {'int': 4942} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4942} |
| `desktopOtherPssKb` | {'int': 4942} |
| `egressTunnelPssKb` | {'int': 4942} |
| `execDaemonPrimaryPssKb` | {'int': 4942} |
| `execDaemonWindowProcesses` | {'int': 4942} |
| `execDaemonWindowPssKb` | {'int': 4942} |
| `exitWatchPssKb` | {'int': 4942} |
| `kind` | {'str': 4942} |
| `memoryTuning` | {'bool': 4942} |
| `memoryWatchPssKb` | {'int': 4942} |
| `picomPssKb` | {'int': 4942} |
| `playwrightServerPssKb` | {'int': 4942} |
| `playwrightWorkerPssKb` | {'int': 4942} |
| `sandHostPssKb` | {'int': 4942} |
| `sessionSyncPssKb` | {'int': 4942} |
| `storeFusePssKb` | {'int': 4942} |
| `supervisorPssKb` | {'int': 4942} |
| `systemdJournaldPssKb` | {'int': 4942} |
| `systemdOtherPssKb` | {'int': 4942} |
| `trustAnchorsPssKb` | {'int': 4942} |
| `uaGovernorPssKb` | {'int': 4942} |
| `unrecognizedNodeProcesses` | {'int': 4942} |
| `unrecognizedNodePssKb` | {'int': 4942} |
| `unrecognizedOtherPssKb` | {'int': 4942} |
| `webBotAuthPssKb` | {'int': 4942} |
| `websockifyPssKb` | {'int': 4942} |
| `windowRouterPssKb` | {'int': 4942} |
| `x11vncPssKb` | {'int': 4942} |
| `xfcePanelPssKb` | {'int': 4942} |
| `xfwm4PssKb` | {'int': 4942} |
| `xvfbPssKb` | {'int': 4942} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1048} |
| `kind` | {'str': 1048} |
| `source` | {'str': 1048} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4942 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
