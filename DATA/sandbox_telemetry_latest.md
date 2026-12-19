# sandbox_telemetry_parse — 2026-12-19 05:43:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6515478 lines=14138
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6356 |
| `process_role_sample` | 6356 |
| `store_fuse_start` | 1416 |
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
| `chromeBrowserPssKb` | {'int': 6356} |
| `chromeGpuPssKb` | {'int': 6356} |
| `chromeOtherPssKb` | {'int': 6356} |
| `chromeProcesses` | {'int': 6356} |
| `chromeProfiles` | {'int': 6356} |
| `chromeRendererMaxPssKb` | {'int': 6356} |
| `chromeRendererPssKb` | {'int': 6356} |
| `chromeRenderers` | {'int': 6356} |
| `chromeTabs` | {'int': 6356} |
| `chromeTabsProbedProfiles` | {'int': 6356} |
| `chromeUtilityPssKb` | {'int': 6356} |
| `desktopPssKb` | {'int': 6356} |
| `hostPssKb` | {'int': 6356} |
| `kind` | {'str': 6356} |
| `memAvailableKb` | {'int': 6356} |
| `memTotalKb` | {'int': 6356} |
| `otherPssKb` | {'int': 6356} |
| `processes` | {'int': 6356} |
| `pssFallbackProcesses` | {'int': 6356} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6356} |
| `boundedLogPssKb` | {'int': 6356} |
| `boxNodeOtherPssKb` | {'int': 6356} |
| `cookiePersistPssKb` | {'int': 6356} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6356} |
| `execDaemonWindowProcesses` | {'int': 6356} |
| `execDaemonWindowPssKb` | {'int': 6356} |
| `kind` | {'str': 6356} |
| `playwrightServerPssKb` | {'int': 6356} |
| `playwrightWorkerPssKb` | {'int': 6356} |
| `sandHostPssKb` | {'int': 6356} |
| `sessionSyncPssKb` | {'int': 6356} |
| `supervisorPssKb` | {'int': 6356} |
| `uaGovernorPssKb` | {'int': 6356} |
| `unrecognizedNodeProcesses` | {'int': 6356} |
| `unrecognizedNodePssKb` | {'int': 6356} |
| `webBotAuthPssKb` | {'int': 6356} |
| `windowRouterPssKb` | {'int': 6356} |
| `xfcePanelPssKb` | {'int': 6356} |
| `xvfbPssKb` | {'int': 6356} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1416} |
| `kind` | {'str': 1416} |
| `source` | {'str': 1416} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6356 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
