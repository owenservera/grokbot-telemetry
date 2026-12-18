# sandbox_telemetry_parse — 2026-12-18 21:54:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6178426 lines=13409
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6026 |
| `process_role_sample` | 6026 |
| `store_fuse_start` | 1347 |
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
| `chromeBrowserPssKb` | {'int': 6026} |
| `chromeGpuPssKb` | {'int': 6026} |
| `chromeOtherPssKb` | {'int': 6026} |
| `chromeProcesses` | {'int': 6026} |
| `chromeProfiles` | {'int': 6026} |
| `chromeRendererMaxPssKb` | {'int': 6026} |
| `chromeRendererPssKb` | {'int': 6026} |
| `chromeRenderers` | {'int': 6026} |
| `chromeTabs` | {'int': 6026} |
| `chromeTabsProbedProfiles` | {'int': 6026} |
| `chromeUtilityPssKb` | {'int': 6026} |
| `desktopPssKb` | {'int': 6026} |
| `hostPssKb` | {'int': 6026} |
| `kind` | {'str': 6026} |
| `memAvailableKb` | {'int': 6026} |
| `memTotalKb` | {'int': 6026} |
| `otherPssKb` | {'int': 6026} |
| `processes` | {'int': 6026} |
| `pssFallbackProcesses` | {'int': 6026} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6026} |
| `boundedLogPssKb` | {'int': 6026} |
| `boxNodeOtherPssKb` | {'int': 6026} |
| `cookiePersistPssKb` | {'int': 6026} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6026} |
| `execDaemonWindowProcesses` | {'int': 6026} |
| `execDaemonWindowPssKb` | {'int': 6026} |
| `kind` | {'str': 6026} |
| `playwrightServerPssKb` | {'int': 6026} |
| `playwrightWorkerPssKb` | {'int': 6026} |
| `sandHostPssKb` | {'int': 6026} |
| `sessionSyncPssKb` | {'int': 6026} |
| `supervisorPssKb` | {'int': 6026} |
| `uaGovernorPssKb` | {'int': 6026} |
| `unrecognizedNodeProcesses` | {'int': 6026} |
| `unrecognizedNodePssKb` | {'int': 6026} |
| `webBotAuthPssKb` | {'int': 6026} |
| `windowRouterPssKb` | {'int': 6026} |
| `xfcePanelPssKb` | {'int': 6026} |
| `xvfbPssKb` | {'int': 6026} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1347} |
| `kind` | {'str': 1347} |
| `source` | {'str': 1347} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6026 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
