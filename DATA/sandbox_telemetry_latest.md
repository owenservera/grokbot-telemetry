# sandbox_telemetry_parse — 2026-12-19 01:15:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6320537 lines=13718
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6165 |
| `process_role_sample` | 6165 |
| `store_fuse_start` | 1378 |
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
| `chromeBrowserPssKb` | {'int': 6165} |
| `chromeGpuPssKb` | {'int': 6165} |
| `chromeOtherPssKb` | {'int': 6165} |
| `chromeProcesses` | {'int': 6165} |
| `chromeProfiles` | {'int': 6165} |
| `chromeRendererMaxPssKb` | {'int': 6165} |
| `chromeRendererPssKb` | {'int': 6165} |
| `chromeRenderers` | {'int': 6165} |
| `chromeTabs` | {'int': 6165} |
| `chromeTabsProbedProfiles` | {'int': 6165} |
| `chromeUtilityPssKb` | {'int': 6165} |
| `desktopPssKb` | {'int': 6165} |
| `hostPssKb` | {'int': 6165} |
| `kind` | {'str': 6165} |
| `memAvailableKb` | {'int': 6165} |
| `memTotalKb` | {'int': 6165} |
| `otherPssKb` | {'int': 6165} |
| `processes` | {'int': 6165} |
| `pssFallbackProcesses` | {'int': 6165} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6165} |
| `boundedLogPssKb` | {'int': 6165} |
| `boxNodeOtherPssKb` | {'int': 6165} |
| `cookiePersistPssKb` | {'int': 6165} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6165} |
| `execDaemonWindowProcesses` | {'int': 6165} |
| `execDaemonWindowPssKb` | {'int': 6165} |
| `kind` | {'str': 6165} |
| `playwrightServerPssKb` | {'int': 6165} |
| `playwrightWorkerPssKb` | {'int': 6165} |
| `sandHostPssKb` | {'int': 6165} |
| `sessionSyncPssKb` | {'int': 6165} |
| `supervisorPssKb` | {'int': 6165} |
| `uaGovernorPssKb` | {'int': 6165} |
| `unrecognizedNodeProcesses` | {'int': 6165} |
| `unrecognizedNodePssKb` | {'int': 6165} |
| `webBotAuthPssKb` | {'int': 6165} |
| `windowRouterPssKb` | {'int': 6165} |
| `xfcePanelPssKb` | {'int': 6165} |
| `xvfbPssKb` | {'int': 6165} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1378} |
| `kind` | {'str': 1378} |
| `source` | {'str': 1378} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6165 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
