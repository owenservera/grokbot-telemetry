# sandbox_telemetry_parse — 2026-12-18 14:40:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5880402 lines=12757
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5735 |
| `process_role_sample` | 5735 |
| `store_fuse_start` | 1277 |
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
| `chromeBrowserPssKb` | {'int': 5735} |
| `chromeGpuPssKb` | {'int': 5735} |
| `chromeOtherPssKb` | {'int': 5735} |
| `chromeProcesses` | {'int': 5735} |
| `chromeProfiles` | {'int': 5735} |
| `chromeRendererMaxPssKb` | {'int': 5735} |
| `chromeRendererPssKb` | {'int': 5735} |
| `chromeRenderers` | {'int': 5735} |
| `chromeTabs` | {'int': 5735} |
| `chromeTabsProbedProfiles` | {'int': 5735} |
| `chromeUtilityPssKb` | {'int': 5735} |
| `desktopPssKb` | {'int': 5735} |
| `hostPssKb` | {'int': 5735} |
| `kind` | {'str': 5735} |
| `memAvailableKb` | {'int': 5735} |
| `memTotalKb` | {'int': 5735} |
| `otherPssKb` | {'int': 5735} |
| `processes` | {'int': 5735} |
| `pssFallbackProcesses` | {'int': 5735} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5735} |
| `boundedLogPssKb` | {'int': 5735} |
| `boxNodeOtherPssKb` | {'int': 5735} |
| `cookiePersistPssKb` | {'int': 5735} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5735} |
| `execDaemonWindowProcesses` | {'int': 5735} |
| `execDaemonWindowPssKb` | {'int': 5735} |
| `kind` | {'str': 5735} |
| `playwrightServerPssKb` | {'int': 5735} |
| `playwrightWorkerPssKb` | {'int': 5735} |
| `sandHostPssKb` | {'int': 5735} |
| `sessionSyncPssKb` | {'int': 5735} |
| `supervisorPssKb` | {'int': 5735} |
| `uaGovernorPssKb` | {'int': 5735} |
| `unrecognizedNodeProcesses` | {'int': 5735} |
| `unrecognizedNodePssKb` | {'int': 5735} |
| `webBotAuthPssKb` | {'int': 5735} |
| `windowRouterPssKb` | {'int': 5735} |
| `xfcePanelPssKb` | {'int': 5735} |
| `xvfbPssKb` | {'int': 5735} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1277} |
| `kind` | {'str': 1277} |
| `source` | {'str': 1277} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5735 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
