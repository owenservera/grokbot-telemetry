# sandbox_telemetry_parse — 2026-12-21 16:16:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6701739 lines=14539
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6538 |
| `process_role_sample` | 6538 |
| `store_fuse_start` | 1451 |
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
| `chromeBrowserPssKb` | {'int': 6538} |
| `chromeGpuPssKb` | {'int': 6538} |
| `chromeOtherPssKb` | {'int': 6538} |
| `chromeProcesses` | {'int': 6538} |
| `chromeProfiles` | {'int': 6538} |
| `chromeRendererMaxPssKb` | {'int': 6538} |
| `chromeRendererPssKb` | {'int': 6538} |
| `chromeRenderers` | {'int': 6538} |
| `chromeTabs` | {'int': 6538} |
| `chromeTabsProbedProfiles` | {'int': 6538} |
| `chromeUtilityPssKb` | {'int': 6538} |
| `desktopPssKb` | {'int': 6538} |
| `hostPssKb` | {'int': 6538} |
| `kind` | {'str': 6538} |
| `memAvailableKb` | {'int': 6538} |
| `memTotalKb` | {'int': 6538} |
| `otherPssKb` | {'int': 6538} |
| `processes` | {'int': 6538} |
| `pssFallbackProcesses` | {'int': 6538} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6538} |
| `boundedLogPssKb` | {'int': 6538} |
| `boxNodeOtherPssKb` | {'int': 6538} |
| `cookiePersistPssKb` | {'int': 6538} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6538} |
| `execDaemonWindowProcesses` | {'int': 6538} |
| `execDaemonWindowPssKb` | {'int': 6538} |
| `kind` | {'str': 6538} |
| `playwrightServerPssKb` | {'int': 6538} |
| `playwrightWorkerPssKb` | {'int': 6538} |
| `sandHostPssKb` | {'int': 6538} |
| `sessionSyncPssKb` | {'int': 6538} |
| `supervisorPssKb` | {'int': 6538} |
| `uaGovernorPssKb` | {'int': 6538} |
| `unrecognizedNodeProcesses` | {'int': 6538} |
| `unrecognizedNodePssKb` | {'int': 6538} |
| `webBotAuthPssKb` | {'int': 6538} |
| `windowRouterPssKb` | {'int': 6538} |
| `xfcePanelPssKb` | {'int': 6538} |
| `xvfbPssKb` | {'int': 6538} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1451} |
| `kind` | {'str': 1451} |
| `source` | {'str': 1451} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6538 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
