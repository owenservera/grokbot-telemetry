# sandbox_telemetry_parse — 2026-12-22 01:39:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7114049 lines=15425
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6942 |
| `process_role_sample` | 6942 |
| `store_fuse_start` | 1529 |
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
| `chromeBrowserPssKb` | {'int': 6942} |
| `chromeGpuPssKb` | {'int': 6942} |
| `chromeOtherPssKb` | {'int': 6942} |
| `chromeProcesses` | {'int': 6942} |
| `chromeProfiles` | {'int': 6942} |
| `chromeRendererMaxPssKb` | {'int': 6942} |
| `chromeRendererPssKb` | {'int': 6942} |
| `chromeRenderers` | {'int': 6942} |
| `chromeTabs` | {'int': 6942} |
| `chromeTabsProbedProfiles` | {'int': 6942} |
| `chromeUtilityPssKb` | {'int': 6942} |
| `desktopPssKb` | {'int': 6942} |
| `hostPssKb` | {'int': 6942} |
| `kind` | {'str': 6942} |
| `memAvailableKb` | {'int': 6942} |
| `memTotalKb` | {'int': 6942} |
| `otherPssKb` | {'int': 6942} |
| `processes` | {'int': 6942} |
| `pssFallbackProcesses` | {'int': 6942} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6942} |
| `boundedLogPssKb` | {'int': 6942} |
| `boxNodeOtherPssKb` | {'int': 6942} |
| `cookiePersistPssKb` | {'int': 6942} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6942} |
| `execDaemonWindowProcesses` | {'int': 6942} |
| `execDaemonWindowPssKb` | {'int': 6942} |
| `kind` | {'str': 6942} |
| `playwrightServerPssKb` | {'int': 6942} |
| `playwrightWorkerPssKb` | {'int': 6942} |
| `sandHostPssKb` | {'int': 6942} |
| `sessionSyncPssKb` | {'int': 6942} |
| `supervisorPssKb` | {'int': 6942} |
| `uaGovernorPssKb` | {'int': 6942} |
| `unrecognizedNodeProcesses` | {'int': 6942} |
| `unrecognizedNodePssKb` | {'int': 6942} |
| `webBotAuthPssKb` | {'int': 6942} |
| `windowRouterPssKb` | {'int': 6942} |
| `xfcePanelPssKb` | {'int': 6942} |
| `xvfbPssKb` | {'int': 6942} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1529} |
| `kind` | {'str': 1529} |
| `source` | {'str': 1529} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6942 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
