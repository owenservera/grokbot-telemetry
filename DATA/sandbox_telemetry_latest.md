# sandbox_telemetry_parse — 2026-12-15 06:45:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2341386 lines=5141
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2285 |
| `process_role_sample` | 2285 |
| `store_fuse_start` | 563 |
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
| `chromeBrowserPssKb` | {'int': 2285} |
| `chromeGpuPssKb` | {'int': 2285} |
| `chromeOtherPssKb` | {'int': 2285} |
| `chromeProcesses` | {'int': 2285} |
| `chromeProfiles` | {'int': 2285} |
| `chromeRendererMaxPssKb` | {'int': 2285} |
| `chromeRendererPssKb` | {'int': 2285} |
| `chromeRenderers` | {'int': 2285} |
| `chromeTabs` | {'int': 2285} |
| `chromeTabsProbedProfiles` | {'int': 2285} |
| `chromeUtilityPssKb` | {'int': 2285} |
| `desktopPssKb` | {'int': 2285} |
| `hostPssKb` | {'int': 2285} |
| `kind` | {'str': 2285} |
| `memAvailableKb` | {'int': 2285} |
| `memTotalKb` | {'int': 2285} |
| `otherPssKb` | {'int': 2285} |
| `processes` | {'int': 2285} |
| `pssFallbackProcesses` | {'int': 2285} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2285} |
| `boundedLogPssKb` | {'int': 2285} |
| `boxNodeOtherPssKb` | {'int': 2285} |
| `cookiePersistPssKb` | {'int': 2285} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2285} |
| `execDaemonWindowProcesses` | {'int': 2285} |
| `execDaemonWindowPssKb` | {'int': 2285} |
| `kind` | {'str': 2285} |
| `playwrightServerPssKb` | {'int': 2285} |
| `playwrightWorkerPssKb` | {'int': 2285} |
| `sandHostPssKb` | {'int': 2285} |
| `sessionSyncPssKb` | {'int': 2285} |
| `supervisorPssKb` | {'int': 2285} |
| `uaGovernorPssKb` | {'int': 2285} |
| `unrecognizedNodeProcesses` | {'int': 2285} |
| `unrecognizedNodePssKb` | {'int': 2285} |
| `webBotAuthPssKb` | {'int': 2285} |
| `windowRouterPssKb` | {'int': 2285} |
| `xfcePanelPssKb` | {'int': 2285} |
| `xvfbPssKb` | {'int': 2285} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 563} |
| `kind` | {'str': 563} |
| `source` | {'str': 563} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2285 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
