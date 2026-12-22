# sandbox_telemetry_parse — 2026-12-22 17:12:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7742869 lines=16798
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7554 |
| `process_role_sample` | 7554 |
| `store_fuse_start` | 1678 |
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
| `chromeBrowserPssKb` | {'int': 7554} |
| `chromeGpuPssKb` | {'int': 7554} |
| `chromeOtherPssKb` | {'int': 7554} |
| `chromeProcesses` | {'int': 7554} |
| `chromeProfiles` | {'int': 7554} |
| `chromeRendererMaxPssKb` | {'int': 7554} |
| `chromeRendererPssKb` | {'int': 7554} |
| `chromeRenderers` | {'int': 7554} |
| `chromeTabs` | {'int': 7554} |
| `chromeTabsProbedProfiles` | {'int': 7554} |
| `chromeUtilityPssKb` | {'int': 7554} |
| `desktopPssKb` | {'int': 7554} |
| `hostPssKb` | {'int': 7554} |
| `kind` | {'str': 7554} |
| `memAvailableKb` | {'int': 7554} |
| `memTotalKb` | {'int': 7554} |
| `otherPssKb` | {'int': 7554} |
| `processes` | {'int': 7554} |
| `pssFallbackProcesses` | {'int': 7554} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7554} |
| `boundedLogPssKb` | {'int': 7554} |
| `boxNodeOtherPssKb` | {'int': 7554} |
| `cookiePersistPssKb` | {'int': 7554} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7554} |
| `execDaemonWindowProcesses` | {'int': 7554} |
| `execDaemonWindowPssKb` | {'int': 7554} |
| `kind` | {'str': 7554} |
| `playwrightServerPssKb` | {'int': 7554} |
| `playwrightWorkerPssKb` | {'int': 7554} |
| `sandHostPssKb` | {'int': 7554} |
| `sessionSyncPssKb` | {'int': 7554} |
| `supervisorPssKb` | {'int': 7554} |
| `uaGovernorPssKb` | {'int': 7554} |
| `unrecognizedNodeProcesses` | {'int': 7554} |
| `unrecognizedNodePssKb` | {'int': 7554} |
| `webBotAuthPssKb` | {'int': 7554} |
| `windowRouterPssKb` | {'int': 7554} |
| `xfcePanelPssKb` | {'int': 7554} |
| `xvfbPssKb` | {'int': 7554} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1678} |
| `kind` | {'str': 1678} |
| `source` | {'str': 1678} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7554 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
