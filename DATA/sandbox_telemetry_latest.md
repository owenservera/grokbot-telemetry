# sandbox_telemetry_parse — 2026-12-15 09:34:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2458799 lines=5399
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2399 |
| `process_role_sample` | 2399 |
| `store_fuse_start` | 593 |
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
| `chromeBrowserPssKb` | {'int': 2399} |
| `chromeGpuPssKb` | {'int': 2399} |
| `chromeOtherPssKb` | {'int': 2399} |
| `chromeProcesses` | {'int': 2399} |
| `chromeProfiles` | {'int': 2399} |
| `chromeRendererMaxPssKb` | {'int': 2399} |
| `chromeRendererPssKb` | {'int': 2399} |
| `chromeRenderers` | {'int': 2399} |
| `chromeTabs` | {'int': 2399} |
| `chromeTabsProbedProfiles` | {'int': 2399} |
| `chromeUtilityPssKb` | {'int': 2399} |
| `desktopPssKb` | {'int': 2399} |
| `hostPssKb` | {'int': 2399} |
| `kind` | {'str': 2399} |
| `memAvailableKb` | {'int': 2399} |
| `memTotalKb` | {'int': 2399} |
| `otherPssKb` | {'int': 2399} |
| `processes` | {'int': 2399} |
| `pssFallbackProcesses` | {'int': 2399} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2399} |
| `boundedLogPssKb` | {'int': 2399} |
| `boxNodeOtherPssKb` | {'int': 2399} |
| `cookiePersistPssKb` | {'int': 2399} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2399} |
| `execDaemonWindowProcesses` | {'int': 2399} |
| `execDaemonWindowPssKb` | {'int': 2399} |
| `kind` | {'str': 2399} |
| `playwrightServerPssKb` | {'int': 2399} |
| `playwrightWorkerPssKb` | {'int': 2399} |
| `sandHostPssKb` | {'int': 2399} |
| `sessionSyncPssKb` | {'int': 2399} |
| `supervisorPssKb` | {'int': 2399} |
| `uaGovernorPssKb` | {'int': 2399} |
| `unrecognizedNodeProcesses` | {'int': 2399} |
| `unrecognizedNodePssKb` | {'int': 2399} |
| `webBotAuthPssKb` | {'int': 2399} |
| `windowRouterPssKb` | {'int': 2399} |
| `xfcePanelPssKb` | {'int': 2399} |
| `xvfbPssKb` | {'int': 2399} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 593} |
| `kind` | {'str': 593} |
| `source` | {'str': 593} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2399 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
