# sandbox_telemetry_parse — 2026-12-17 19:01:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5036051 lines=10932
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4910 |
| `process_role_sample` | 4910 |
| `store_fuse_start` | 1102 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4910} |
| `chromeGpuPssKb` | {'int': 4910} |
| `chromeOtherPssKb` | {'int': 4910} |
| `chromeProcesses` | {'int': 4910} |
| `chromeProfiles` | {'int': 4910} |
| `chromeRendererMaxPssKb` | {'int': 4910} |
| `chromeRendererPssKb` | {'int': 4910} |
| `chromeRenderers` | {'int': 4910} |
| `chromeTabs` | {'int': 4910} |
| `chromeTabsProbedProfiles` | {'int': 4910} |
| `chromeUtilityPssKb` | {'int': 4910} |
| `desktopPssKb` | {'int': 4910} |
| `hostPssKb` | {'int': 4910} |
| `kind` | {'str': 4910} |
| `memAvailableKb` | {'int': 4910} |
| `memTotalKb` | {'int': 4910} |
| `otherPssKb` | {'int': 4910} |
| `processes` | {'int': 4910} |
| `pssFallbackProcesses` | {'int': 4910} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4910} |
| `boundedLogPssKb` | {'int': 4910} |
| `boxNodeOtherPssKb` | {'int': 4910} |
| `cookiePersistPssKb` | {'int': 4910} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4910} |
| `execDaemonWindowProcesses` | {'int': 4910} |
| `execDaemonWindowPssKb` | {'int': 4910} |
| `kind` | {'str': 4910} |
| `playwrightServerPssKb` | {'int': 4910} |
| `playwrightWorkerPssKb` | {'int': 4910} |
| `sandHostPssKb` | {'int': 4910} |
| `sessionSyncPssKb` | {'int': 4910} |
| `supervisorPssKb` | {'int': 4910} |
| `uaGovernorPssKb` | {'int': 4910} |
| `unrecognizedNodeProcesses` | {'int': 4910} |
| `unrecognizedNodePssKb` | {'int': 4910} |
| `webBotAuthPssKb` | {'int': 4910} |
| `windowRouterPssKb` | {'int': 4910} |
| `xfcePanelPssKb` | {'int': 4910} |
| `xvfbPssKb` | {'int': 4910} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1102} |
| `kind` | {'str': 1102} |
| `source` | {'str': 1102} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4910 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
