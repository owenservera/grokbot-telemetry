# sandbox_telemetry_parse — 2026-12-22 02:44:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7155172 lines=15517
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6982 |
| `process_role_sample` | 6982 |
| `store_fuse_start` | 1541 |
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
| `chromeBrowserPssKb` | {'int': 6982} |
| `chromeGpuPssKb` | {'int': 6982} |
| `chromeOtherPssKb` | {'int': 6982} |
| `chromeProcesses` | {'int': 6982} |
| `chromeProfiles` | {'int': 6982} |
| `chromeRendererMaxPssKb` | {'int': 6982} |
| `chromeRendererPssKb` | {'int': 6982} |
| `chromeRenderers` | {'int': 6982} |
| `chromeTabs` | {'int': 6982} |
| `chromeTabsProbedProfiles` | {'int': 6982} |
| `chromeUtilityPssKb` | {'int': 6982} |
| `desktopPssKb` | {'int': 6982} |
| `hostPssKb` | {'int': 6982} |
| `kind` | {'str': 6982} |
| `memAvailableKb` | {'int': 6982} |
| `memTotalKb` | {'int': 6982} |
| `otherPssKb` | {'int': 6982} |
| `processes` | {'int': 6982} |
| `pssFallbackProcesses` | {'int': 6982} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6982} |
| `boundedLogPssKb` | {'int': 6982} |
| `boxNodeOtherPssKb` | {'int': 6982} |
| `cookiePersistPssKb` | {'int': 6982} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6982} |
| `execDaemonWindowProcesses` | {'int': 6982} |
| `execDaemonWindowPssKb` | {'int': 6982} |
| `kind` | {'str': 6982} |
| `playwrightServerPssKb` | {'int': 6982} |
| `playwrightWorkerPssKb` | {'int': 6982} |
| `sandHostPssKb` | {'int': 6982} |
| `sessionSyncPssKb` | {'int': 6982} |
| `supervisorPssKb` | {'int': 6982} |
| `uaGovernorPssKb` | {'int': 6982} |
| `unrecognizedNodeProcesses` | {'int': 6982} |
| `unrecognizedNodePssKb` | {'int': 6982} |
| `webBotAuthPssKb` | {'int': 6982} |
| `windowRouterPssKb` | {'int': 6982} |
| `xfcePanelPssKb` | {'int': 6982} |
| `xvfbPssKb` | {'int': 6982} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1541} |
| `kind` | {'str': 1541} |
| `source` | {'str': 1541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6982 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
