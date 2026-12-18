# sandbox_telemetry_parse — 2026-12-18 13:42:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5847537 lines=12684
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5703 |
| `process_role_sample` | 5703 |
| `store_fuse_start` | 1268 |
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
| `chromeBrowserPssKb` | {'int': 5703} |
| `chromeGpuPssKb` | {'int': 5703} |
| `chromeOtherPssKb` | {'int': 5703} |
| `chromeProcesses` | {'int': 5703} |
| `chromeProfiles` | {'int': 5703} |
| `chromeRendererMaxPssKb` | {'int': 5703} |
| `chromeRendererPssKb` | {'int': 5703} |
| `chromeRenderers` | {'int': 5703} |
| `chromeTabs` | {'int': 5703} |
| `chromeTabsProbedProfiles` | {'int': 5703} |
| `chromeUtilityPssKb` | {'int': 5703} |
| `desktopPssKb` | {'int': 5703} |
| `hostPssKb` | {'int': 5703} |
| `kind` | {'str': 5703} |
| `memAvailableKb` | {'int': 5703} |
| `memTotalKb` | {'int': 5703} |
| `otherPssKb` | {'int': 5703} |
| `processes` | {'int': 5703} |
| `pssFallbackProcesses` | {'int': 5703} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5703} |
| `boundedLogPssKb` | {'int': 5703} |
| `boxNodeOtherPssKb` | {'int': 5703} |
| `cookiePersistPssKb` | {'int': 5703} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5703} |
| `execDaemonWindowProcesses` | {'int': 5703} |
| `execDaemonWindowPssKb` | {'int': 5703} |
| `kind` | {'str': 5703} |
| `playwrightServerPssKb` | {'int': 5703} |
| `playwrightWorkerPssKb` | {'int': 5703} |
| `sandHostPssKb` | {'int': 5703} |
| `sessionSyncPssKb` | {'int': 5703} |
| `supervisorPssKb` | {'int': 5703} |
| `uaGovernorPssKb` | {'int': 5703} |
| `unrecognizedNodeProcesses` | {'int': 5703} |
| `unrecognizedNodePssKb` | {'int': 5703} |
| `webBotAuthPssKb` | {'int': 5703} |
| `windowRouterPssKb` | {'int': 5703} |
| `xfcePanelPssKb` | {'int': 5703} |
| `xvfbPssKb` | {'int': 5703} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1268} |
| `kind` | {'str': 1268} |
| `source` | {'str': 1268} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5703 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
