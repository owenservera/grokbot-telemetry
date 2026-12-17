# sandbox_telemetry_parse — 2026-12-17 08:50:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4571362 lines=9937
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4457 |
| `process_role_sample` | 4457 |
| `store_fuse_start` | 1013 |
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
| `chromeBrowserPssKb` | {'int': 4457} |
| `chromeGpuPssKb` | {'int': 4457} |
| `chromeOtherPssKb` | {'int': 4457} |
| `chromeProcesses` | {'int': 4457} |
| `chromeProfiles` | {'int': 4457} |
| `chromeRendererMaxPssKb` | {'int': 4457} |
| `chromeRendererPssKb` | {'int': 4457} |
| `chromeRenderers` | {'int': 4457} |
| `chromeTabs` | {'int': 4457} |
| `chromeTabsProbedProfiles` | {'int': 4457} |
| `chromeUtilityPssKb` | {'int': 4457} |
| `desktopPssKb` | {'int': 4457} |
| `hostPssKb` | {'int': 4457} |
| `kind` | {'str': 4457} |
| `memAvailableKb` | {'int': 4457} |
| `memTotalKb` | {'int': 4457} |
| `otherPssKb` | {'int': 4457} |
| `processes` | {'int': 4457} |
| `pssFallbackProcesses` | {'int': 4457} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4457} |
| `boundedLogPssKb` | {'int': 4457} |
| `boxNodeOtherPssKb` | {'int': 4457} |
| `cookiePersistPssKb` | {'int': 4457} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4457} |
| `execDaemonWindowProcesses` | {'int': 4457} |
| `execDaemonWindowPssKb` | {'int': 4457} |
| `kind` | {'str': 4457} |
| `playwrightServerPssKb` | {'int': 4457} |
| `playwrightWorkerPssKb` | {'int': 4457} |
| `sandHostPssKb` | {'int': 4457} |
| `sessionSyncPssKb` | {'int': 4457} |
| `supervisorPssKb` | {'int': 4457} |
| `uaGovernorPssKb` | {'int': 4457} |
| `unrecognizedNodeProcesses` | {'int': 4457} |
| `unrecognizedNodePssKb` | {'int': 4457} |
| `webBotAuthPssKb` | {'int': 4457} |
| `windowRouterPssKb` | {'int': 4457} |
| `xfcePanelPssKb` | {'int': 4457} |
| `xvfbPssKb` | {'int': 4457} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1013} |
| `kind` | {'str': 1013} |
| `source` | {'str': 1013} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4457 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
