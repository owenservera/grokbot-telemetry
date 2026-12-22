# sandbox_telemetry_parse — 2026-12-22 08:10:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7385562 lines=16018
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7207 |
| `process_role_sample` | 7207 |
| `store_fuse_start` | 1592 |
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
| `chromeBrowserPssKb` | {'int': 7207} |
| `chromeGpuPssKb` | {'int': 7207} |
| `chromeOtherPssKb` | {'int': 7207} |
| `chromeProcesses` | {'int': 7207} |
| `chromeProfiles` | {'int': 7207} |
| `chromeRendererMaxPssKb` | {'int': 7207} |
| `chromeRendererPssKb` | {'int': 7207} |
| `chromeRenderers` | {'int': 7207} |
| `chromeTabs` | {'int': 7207} |
| `chromeTabsProbedProfiles` | {'int': 7207} |
| `chromeUtilityPssKb` | {'int': 7207} |
| `desktopPssKb` | {'int': 7207} |
| `hostPssKb` | {'int': 7207} |
| `kind` | {'str': 7207} |
| `memAvailableKb` | {'int': 7207} |
| `memTotalKb` | {'int': 7207} |
| `otherPssKb` | {'int': 7207} |
| `processes` | {'int': 7207} |
| `pssFallbackProcesses` | {'int': 7207} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7207} |
| `boundedLogPssKb` | {'int': 7207} |
| `boxNodeOtherPssKb` | {'int': 7207} |
| `cookiePersistPssKb` | {'int': 7207} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7207} |
| `execDaemonWindowProcesses` | {'int': 7207} |
| `execDaemonWindowPssKb` | {'int': 7207} |
| `kind` | {'str': 7207} |
| `playwrightServerPssKb` | {'int': 7207} |
| `playwrightWorkerPssKb` | {'int': 7207} |
| `sandHostPssKb` | {'int': 7207} |
| `sessionSyncPssKb` | {'int': 7207} |
| `supervisorPssKb` | {'int': 7207} |
| `uaGovernorPssKb` | {'int': 7207} |
| `unrecognizedNodeProcesses` | {'int': 7207} |
| `unrecognizedNodePssKb` | {'int': 7207} |
| `webBotAuthPssKb` | {'int': 7207} |
| `windowRouterPssKb` | {'int': 7207} |
| `xfcePanelPssKb` | {'int': 7207} |
| `xvfbPssKb` | {'int': 7207} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1592} |
| `kind` | {'str': 1592} |
| `source` | {'str': 1592} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7207 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
