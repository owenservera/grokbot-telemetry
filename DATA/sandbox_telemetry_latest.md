# sandbox_telemetry_parse — 2026-12-17 09:08:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4584580 lines=9964
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4470 |
| `process_role_sample` | 4470 |
| `store_fuse_start` | 1014 |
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
| `chromeBrowserPssKb` | {'int': 4470} |
| `chromeGpuPssKb` | {'int': 4470} |
| `chromeOtherPssKb` | {'int': 4470} |
| `chromeProcesses` | {'int': 4470} |
| `chromeProfiles` | {'int': 4470} |
| `chromeRendererMaxPssKb` | {'int': 4470} |
| `chromeRendererPssKb` | {'int': 4470} |
| `chromeRenderers` | {'int': 4470} |
| `chromeTabs` | {'int': 4470} |
| `chromeTabsProbedProfiles` | {'int': 4470} |
| `chromeUtilityPssKb` | {'int': 4470} |
| `desktopPssKb` | {'int': 4470} |
| `hostPssKb` | {'int': 4470} |
| `kind` | {'str': 4470} |
| `memAvailableKb` | {'int': 4470} |
| `memTotalKb` | {'int': 4470} |
| `otherPssKb` | {'int': 4470} |
| `processes` | {'int': 4470} |
| `pssFallbackProcesses` | {'int': 4470} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4470} |
| `boundedLogPssKb` | {'int': 4470} |
| `boxNodeOtherPssKb` | {'int': 4470} |
| `cookiePersistPssKb` | {'int': 4470} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4470} |
| `execDaemonWindowProcesses` | {'int': 4470} |
| `execDaemonWindowPssKb` | {'int': 4470} |
| `kind` | {'str': 4470} |
| `playwrightServerPssKb` | {'int': 4470} |
| `playwrightWorkerPssKb` | {'int': 4470} |
| `sandHostPssKb` | {'int': 4470} |
| `sessionSyncPssKb` | {'int': 4470} |
| `supervisorPssKb` | {'int': 4470} |
| `uaGovernorPssKb` | {'int': 4470} |
| `unrecognizedNodeProcesses` | {'int': 4470} |
| `unrecognizedNodePssKb` | {'int': 4470} |
| `webBotAuthPssKb` | {'int': 4470} |
| `windowRouterPssKb` | {'int': 4470} |
| `xfcePanelPssKb` | {'int': 4470} |
| `xvfbPssKb` | {'int': 4470} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1014} |
| `kind` | {'str': 1014} |
| `source` | {'str': 1014} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4470 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
