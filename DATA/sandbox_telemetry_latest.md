# sandbox_telemetry_parse — 2026-12-19 05:53:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6525611 lines=14159
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6366 |
| `process_role_sample` | 6366 |
| `store_fuse_start` | 1417 |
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
| `chromeBrowserPssKb` | {'int': 6366} |
| `chromeGpuPssKb` | {'int': 6366} |
| `chromeOtherPssKb` | {'int': 6366} |
| `chromeProcesses` | {'int': 6366} |
| `chromeProfiles` | {'int': 6366} |
| `chromeRendererMaxPssKb` | {'int': 6366} |
| `chromeRendererPssKb` | {'int': 6366} |
| `chromeRenderers` | {'int': 6366} |
| `chromeTabs` | {'int': 6366} |
| `chromeTabsProbedProfiles` | {'int': 6366} |
| `chromeUtilityPssKb` | {'int': 6366} |
| `desktopPssKb` | {'int': 6366} |
| `hostPssKb` | {'int': 6366} |
| `kind` | {'str': 6366} |
| `memAvailableKb` | {'int': 6366} |
| `memTotalKb` | {'int': 6366} |
| `otherPssKb` | {'int': 6366} |
| `processes` | {'int': 6366} |
| `pssFallbackProcesses` | {'int': 6366} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6366} |
| `boundedLogPssKb` | {'int': 6366} |
| `boxNodeOtherPssKb` | {'int': 6366} |
| `cookiePersistPssKb` | {'int': 6366} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6366} |
| `execDaemonWindowProcesses` | {'int': 6366} |
| `execDaemonWindowPssKb` | {'int': 6366} |
| `kind` | {'str': 6366} |
| `playwrightServerPssKb` | {'int': 6366} |
| `playwrightWorkerPssKb` | {'int': 6366} |
| `sandHostPssKb` | {'int': 6366} |
| `sessionSyncPssKb` | {'int': 6366} |
| `supervisorPssKb` | {'int': 6366} |
| `uaGovernorPssKb` | {'int': 6366} |
| `unrecognizedNodeProcesses` | {'int': 6366} |
| `unrecognizedNodePssKb` | {'int': 6366} |
| `webBotAuthPssKb` | {'int': 6366} |
| `windowRouterPssKb` | {'int': 6366} |
| `xfcePanelPssKb` | {'int': 6366} |
| `xvfbPssKb` | {'int': 6366} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1417} |
| `kind` | {'str': 1417} |
| `source` | {'str': 1417} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6366 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
