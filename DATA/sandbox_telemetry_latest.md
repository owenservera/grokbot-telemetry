# sandbox_telemetry_parse — 2026-12-18 20:55:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6133496 lines=13312
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5982 |
| `process_role_sample` | 5982 |
| `store_fuse_start` | 1338 |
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
| `chromeBrowserPssKb` | {'int': 5982} |
| `chromeGpuPssKb` | {'int': 5982} |
| `chromeOtherPssKb` | {'int': 5982} |
| `chromeProcesses` | {'int': 5982} |
| `chromeProfiles` | {'int': 5982} |
| `chromeRendererMaxPssKb` | {'int': 5982} |
| `chromeRendererPssKb` | {'int': 5982} |
| `chromeRenderers` | {'int': 5982} |
| `chromeTabs` | {'int': 5982} |
| `chromeTabsProbedProfiles` | {'int': 5982} |
| `chromeUtilityPssKb` | {'int': 5982} |
| `desktopPssKb` | {'int': 5982} |
| `hostPssKb` | {'int': 5982} |
| `kind` | {'str': 5982} |
| `memAvailableKb` | {'int': 5982} |
| `memTotalKb` | {'int': 5982} |
| `otherPssKb` | {'int': 5982} |
| `processes` | {'int': 5982} |
| `pssFallbackProcesses` | {'int': 5982} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5982} |
| `boundedLogPssKb` | {'int': 5982} |
| `boxNodeOtherPssKb` | {'int': 5982} |
| `cookiePersistPssKb` | {'int': 5982} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5982} |
| `execDaemonWindowProcesses` | {'int': 5982} |
| `execDaemonWindowPssKb` | {'int': 5982} |
| `kind` | {'str': 5982} |
| `playwrightServerPssKb` | {'int': 5982} |
| `playwrightWorkerPssKb` | {'int': 5982} |
| `sandHostPssKb` | {'int': 5982} |
| `sessionSyncPssKb` | {'int': 5982} |
| `supervisorPssKb` | {'int': 5982} |
| `uaGovernorPssKb` | {'int': 5982} |
| `unrecognizedNodeProcesses` | {'int': 5982} |
| `unrecognizedNodePssKb` | {'int': 5982} |
| `webBotAuthPssKb` | {'int': 5982} |
| `windowRouterPssKb` | {'int': 5982} |
| `xfcePanelPssKb` | {'int': 5982} |
| `xvfbPssKb` | {'int': 5982} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1338} |
| `kind` | {'str': 1338} |
| `source` | {'str': 1338} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5982 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
