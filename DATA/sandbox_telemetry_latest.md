# sandbox_telemetry_parse — 2026-12-19 04:01:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6446828 lines=13987
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6289 |
| `process_role_sample` | 6289 |
| `store_fuse_start` | 1399 |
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
| `chromeBrowserPssKb` | {'int': 6289} |
| `chromeGpuPssKb` | {'int': 6289} |
| `chromeOtherPssKb` | {'int': 6289} |
| `chromeProcesses` | {'int': 6289} |
| `chromeProfiles` | {'int': 6289} |
| `chromeRendererMaxPssKb` | {'int': 6289} |
| `chromeRendererPssKb` | {'int': 6289} |
| `chromeRenderers` | {'int': 6289} |
| `chromeTabs` | {'int': 6289} |
| `chromeTabsProbedProfiles` | {'int': 6289} |
| `chromeUtilityPssKb` | {'int': 6289} |
| `desktopPssKb` | {'int': 6289} |
| `hostPssKb` | {'int': 6289} |
| `kind` | {'str': 6289} |
| `memAvailableKb` | {'int': 6289} |
| `memTotalKb` | {'int': 6289} |
| `otherPssKb` | {'int': 6289} |
| `processes` | {'int': 6289} |
| `pssFallbackProcesses` | {'int': 6289} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6289} |
| `boundedLogPssKb` | {'int': 6289} |
| `boxNodeOtherPssKb` | {'int': 6289} |
| `cookiePersistPssKb` | {'int': 6289} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6289} |
| `execDaemonWindowProcesses` | {'int': 6289} |
| `execDaemonWindowPssKb` | {'int': 6289} |
| `kind` | {'str': 6289} |
| `playwrightServerPssKb` | {'int': 6289} |
| `playwrightWorkerPssKb` | {'int': 6289} |
| `sandHostPssKb` | {'int': 6289} |
| `sessionSyncPssKb` | {'int': 6289} |
| `supervisorPssKb` | {'int': 6289} |
| `uaGovernorPssKb` | {'int': 6289} |
| `unrecognizedNodeProcesses` | {'int': 6289} |
| `unrecognizedNodePssKb` | {'int': 6289} |
| `webBotAuthPssKb` | {'int': 6289} |
| `windowRouterPssKb` | {'int': 6289} |
| `xfcePanelPssKb` | {'int': 6289} |
| `xvfbPssKb` | {'int': 6289} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1399} |
| `kind` | {'str': 1399} |
| `source` | {'str': 1399} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6289 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
