# sandbox_telemetry_parse — 2026-12-15 08:37:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2420599 lines=5314
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2362 |
| `process_role_sample` | 2362 |
| `store_fuse_start` | 582 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2362} |
| `chromeGpuPssKb` | {'int': 2362} |
| `chromeOtherPssKb` | {'int': 2362} |
| `chromeProcesses` | {'int': 2362} |
| `chromeProfiles` | {'int': 2362} |
| `chromeRendererMaxPssKb` | {'int': 2362} |
| `chromeRendererPssKb` | {'int': 2362} |
| `chromeRenderers` | {'int': 2362} |
| `chromeTabs` | {'int': 2362} |
| `chromeTabsProbedProfiles` | {'int': 2362} |
| `chromeUtilityPssKb` | {'int': 2362} |
| `desktopPssKb` | {'int': 2362} |
| `hostPssKb` | {'int': 2362} |
| `kind` | {'str': 2362} |
| `memAvailableKb` | {'int': 2362} |
| `memTotalKb` | {'int': 2362} |
| `otherPssKb` | {'int': 2362} |
| `processes` | {'int': 2362} |
| `pssFallbackProcesses` | {'int': 2362} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2362} |
| `boundedLogPssKb` | {'int': 2362} |
| `boxNodeOtherPssKb` | {'int': 2362} |
| `cookiePersistPssKb` | {'int': 2362} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2362} |
| `execDaemonWindowProcesses` | {'int': 2362} |
| `execDaemonWindowPssKb` | {'int': 2362} |
| `kind` | {'str': 2362} |
| `playwrightServerPssKb` | {'int': 2362} |
| `playwrightWorkerPssKb` | {'int': 2362} |
| `sandHostPssKb` | {'int': 2362} |
| `sessionSyncPssKb` | {'int': 2362} |
| `supervisorPssKb` | {'int': 2362} |
| `uaGovernorPssKb` | {'int': 2362} |
| `unrecognizedNodeProcesses` | {'int': 2362} |
| `unrecognizedNodePssKb` | {'int': 2362} |
| `webBotAuthPssKb` | {'int': 2362} |
| `windowRouterPssKb` | {'int': 2362} |
| `xfcePanelPssKb` | {'int': 2362} |
| `xvfbPssKb` | {'int': 2362} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 582} |
| `kind` | {'str': 582} |
| `source` | {'str': 582} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2362 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
