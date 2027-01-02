# sandbox_telemetry_parse — 2027-01-02 13:26:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7801148 lines=11145
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5032 |
| `process_role_sample` | 5032 |
| `store_fuse_start` | 1069 |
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
| `chromeBrowserPssKb` | {'int': 5032} |
| `chromeGpuPssKb` | {'int': 5032} |
| `chromeOtherPssKb` | {'int': 5032} |
| `chromeProcesses` | {'int': 5032} |
| `chromeProfiles` | {'int': 5032} |
| `chromeRendererMaxPssKb` | {'int': 5032} |
| `chromeRendererPssKb` | {'int': 5032} |
| `chromeRenderers` | {'int': 5032} |
| `chromeTabs` | {'int': 5032} |
| `chromeTabsProbedProfiles` | {'int': 5032} |
| `chromeUtilityPssKb` | {'int': 5032} |
| `desktopPssKb` | {'int': 5032} |
| `hostPssKb` | {'int': 5032} |
| `initMode` | {'str': 5032} |
| `kind` | {'str': 5032} |
| `memAvailableKb` | {'int': 5032} |
| `memTotalKb` | {'int': 5032} |
| `memoryTuning` | {'bool': 5032} |
| `otherPssKb` | {'int': 5032} |
| `processes` | {'int': 5032} |
| `pssFallbackProcesses` | {'int': 5032} |
| `pssShmemKb` | {'int': 5032} |
| `shmemKb` | {'int': 5032} |
| `systemdProcesses` | {'int': 5032} |
| `systemdPssKb` | {'int': 5032} |
| `tmpfsDevShmKb` | {'int': 5032} |
| `tmpfsOtherKb` | {'int': 5032} |
| `tmpfsRunKb` | {'int': 5032} |
| `tmpfsRunUserKb` | {'int': 5032} |
| `tmpfsTailnetKb` | {'int': 5032} |
| `tmpfsTotalUsedKb` | {'int': 5032} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5032} |
| `boundedLogPssKb` | {'int': 5032} |
| `boxNodeOtherPssKb` | {'int': 5032} |
| `boxSystemPssKb` | {'int': 5032} |
| `cookiePersistPssKb` | {'int': 5032} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5032} |
| `desktopOtherPssKb` | {'int': 5032} |
| `egressTunnelPssKb` | {'int': 5032} |
| `execDaemonPrimaryPssKb` | {'int': 5032} |
| `execDaemonWindowProcesses` | {'int': 5032} |
| `execDaemonWindowPssKb` | {'int': 5032} |
| `exitWatchPssKb` | {'int': 5032} |
| `kind` | {'str': 5032} |
| `memoryTuning` | {'bool': 5032} |
| `memoryWatchPssKb` | {'int': 5032} |
| `picomPssKb` | {'int': 5032} |
| `playwrightServerPssKb` | {'int': 5032} |
| `playwrightWorkerPssKb` | {'int': 5032} |
| `sandHostPssKb` | {'int': 5032} |
| `sessionSyncPssKb` | {'int': 5032} |
| `storeFusePssKb` | {'int': 5032} |
| `supervisorPssKb` | {'int': 5032} |
| `systemdJournaldPssKb` | {'int': 5032} |
| `systemdOtherPssKb` | {'int': 5032} |
| `trustAnchorsPssKb` | {'int': 5032} |
| `uaGovernorPssKb` | {'int': 5032} |
| `unrecognizedNodeProcesses` | {'int': 5032} |
| `unrecognizedNodePssKb` | {'int': 5032} |
| `unrecognizedOtherPssKb` | {'int': 5032} |
| `webBotAuthPssKb` | {'int': 5032} |
| `websockifyPssKb` | {'int': 5032} |
| `windowRouterPssKb` | {'int': 5032} |
| `x11vncPssKb` | {'int': 5032} |
| `xfcePanelPssKb` | {'int': 5032} |
| `xfwm4PssKb` | {'int': 5032} |
| `xvfbPssKb` | {'int': 5032} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1069} |
| `kind` | {'str': 1069} |
| `source` | {'str': 1069} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5032 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
