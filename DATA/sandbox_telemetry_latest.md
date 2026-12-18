# sandbox_telemetry_parse — 2026-12-18 05:31:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5497838 lines=11925
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5361 |
| `process_role_sample` | 5361 |
| `store_fuse_start` | 1193 |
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
| `chromeBrowserPssKb` | {'int': 5361} |
| `chromeGpuPssKb` | {'int': 5361} |
| `chromeOtherPssKb` | {'int': 5361} |
| `chromeProcesses` | {'int': 5361} |
| `chromeProfiles` | {'int': 5361} |
| `chromeRendererMaxPssKb` | {'int': 5361} |
| `chromeRendererPssKb` | {'int': 5361} |
| `chromeRenderers` | {'int': 5361} |
| `chromeTabs` | {'int': 5361} |
| `chromeTabsProbedProfiles` | {'int': 5361} |
| `chromeUtilityPssKb` | {'int': 5361} |
| `desktopPssKb` | {'int': 5361} |
| `hostPssKb` | {'int': 5361} |
| `kind` | {'str': 5361} |
| `memAvailableKb` | {'int': 5361} |
| `memTotalKb` | {'int': 5361} |
| `otherPssKb` | {'int': 5361} |
| `processes` | {'int': 5361} |
| `pssFallbackProcesses` | {'int': 5361} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5361} |
| `boundedLogPssKb` | {'int': 5361} |
| `boxNodeOtherPssKb` | {'int': 5361} |
| `cookiePersistPssKb` | {'int': 5361} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5361} |
| `execDaemonWindowProcesses` | {'int': 5361} |
| `execDaemonWindowPssKb` | {'int': 5361} |
| `kind` | {'str': 5361} |
| `playwrightServerPssKb` | {'int': 5361} |
| `playwrightWorkerPssKb` | {'int': 5361} |
| `sandHostPssKb` | {'int': 5361} |
| `sessionSyncPssKb` | {'int': 5361} |
| `supervisorPssKb` | {'int': 5361} |
| `uaGovernorPssKb` | {'int': 5361} |
| `unrecognizedNodeProcesses` | {'int': 5361} |
| `unrecognizedNodePssKb` | {'int': 5361} |
| `webBotAuthPssKb` | {'int': 5361} |
| `windowRouterPssKb` | {'int': 5361} |
| `xfcePanelPssKb` | {'int': 5361} |
| `xvfbPssKb` | {'int': 5361} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1193} |
| `kind` | {'str': 1193} |
| `source` | {'str': 1193} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5361 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
