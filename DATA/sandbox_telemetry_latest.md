# sandbox_telemetry_parse — 2027-01-02 15:15:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7899191 lines=11289
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5095 |
| `process_role_sample` | 5095 |
| `store_fuse_start` | 1087 |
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
| `chromeBrowserPssKb` | {'int': 5095} |
| `chromeGpuPssKb` | {'int': 5095} |
| `chromeOtherPssKb` | {'int': 5095} |
| `chromeProcesses` | {'int': 5095} |
| `chromeProfiles` | {'int': 5095} |
| `chromeRendererMaxPssKb` | {'int': 5095} |
| `chromeRendererPssKb` | {'int': 5095} |
| `chromeRenderers` | {'int': 5095} |
| `chromeTabs` | {'int': 5095} |
| `chromeTabsProbedProfiles` | {'int': 5095} |
| `chromeUtilityPssKb` | {'int': 5095} |
| `desktopPssKb` | {'int': 5095} |
| `hostPssKb` | {'int': 5095} |
| `initMode` | {'str': 5095} |
| `kind` | {'str': 5095} |
| `memAvailableKb` | {'int': 5095} |
| `memTotalKb` | {'int': 5095} |
| `memoryTuning` | {'bool': 5095} |
| `otherPssKb` | {'int': 5095} |
| `processes` | {'int': 5095} |
| `pssFallbackProcesses` | {'int': 5095} |
| `pssShmemKb` | {'int': 5095} |
| `shmemKb` | {'int': 5095} |
| `systemdProcesses` | {'int': 5095} |
| `systemdPssKb` | {'int': 5095} |
| `tmpfsDevShmKb` | {'int': 5095} |
| `tmpfsOtherKb` | {'int': 5095} |
| `tmpfsRunKb` | {'int': 5095} |
| `tmpfsRunUserKb` | {'int': 5095} |
| `tmpfsTailnetKb` | {'int': 5095} |
| `tmpfsTotalUsedKb` | {'int': 5095} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5095} |
| `boundedLogPssKb` | {'int': 5095} |
| `boxNodeOtherPssKb` | {'int': 5095} |
| `boxSystemPssKb` | {'int': 5095} |
| `cookiePersistPssKb` | {'int': 5095} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5095} |
| `desktopOtherPssKb` | {'int': 5095} |
| `egressTunnelPssKb` | {'int': 5095} |
| `execDaemonPrimaryPssKb` | {'int': 5095} |
| `execDaemonWindowProcesses` | {'int': 5095} |
| `execDaemonWindowPssKb` | {'int': 5095} |
| `exitWatchPssKb` | {'int': 5095} |
| `kind` | {'str': 5095} |
| `memoryTuning` | {'bool': 5095} |
| `memoryWatchPssKb` | {'int': 5095} |
| `picomPssKb` | {'int': 5095} |
| `playwrightServerPssKb` | {'int': 5095} |
| `playwrightWorkerPssKb` | {'int': 5095} |
| `sandHostPssKb` | {'int': 5095} |
| `sessionSyncPssKb` | {'int': 5095} |
| `storeFusePssKb` | {'int': 5095} |
| `supervisorPssKb` | {'int': 5095} |
| `systemdJournaldPssKb` | {'int': 5095} |
| `systemdOtherPssKb` | {'int': 5095} |
| `trustAnchorsPssKb` | {'int': 5095} |
| `uaGovernorPssKb` | {'int': 5095} |
| `unrecognizedNodeProcesses` | {'int': 5095} |
| `unrecognizedNodePssKb` | {'int': 5095} |
| `unrecognizedOtherPssKb` | {'int': 5095} |
| `webBotAuthPssKb` | {'int': 5095} |
| `websockifyPssKb` | {'int': 5095} |
| `windowRouterPssKb` | {'int': 5095} |
| `x11vncPssKb` | {'int': 5095} |
| `xfcePanelPssKb` | {'int': 5095} |
| `xfwm4PssKb` | {'int': 5095} |
| `xvfbPssKb` | {'int': 5095} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1087} |
| `kind` | {'str': 1087} |
| `source` | {'str': 1087} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5095 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
