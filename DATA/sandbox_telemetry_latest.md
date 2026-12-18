# sandbox_telemetry_parse — 2026-12-18 07:25:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5577704 lines=12100
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5439 |
| `process_role_sample` | 5439 |
| `store_fuse_start` | 1212 |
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
| `chromeBrowserPssKb` | {'int': 5439} |
| `chromeGpuPssKb` | {'int': 5439} |
| `chromeOtherPssKb` | {'int': 5439} |
| `chromeProcesses` | {'int': 5439} |
| `chromeProfiles` | {'int': 5439} |
| `chromeRendererMaxPssKb` | {'int': 5439} |
| `chromeRendererPssKb` | {'int': 5439} |
| `chromeRenderers` | {'int': 5439} |
| `chromeTabs` | {'int': 5439} |
| `chromeTabsProbedProfiles` | {'int': 5439} |
| `chromeUtilityPssKb` | {'int': 5439} |
| `desktopPssKb` | {'int': 5439} |
| `hostPssKb` | {'int': 5439} |
| `kind` | {'str': 5439} |
| `memAvailableKb` | {'int': 5439} |
| `memTotalKb` | {'int': 5439} |
| `otherPssKb` | {'int': 5439} |
| `processes` | {'int': 5439} |
| `pssFallbackProcesses` | {'int': 5439} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5439} |
| `boundedLogPssKb` | {'int': 5439} |
| `boxNodeOtherPssKb` | {'int': 5439} |
| `cookiePersistPssKb` | {'int': 5439} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5439} |
| `execDaemonWindowProcesses` | {'int': 5439} |
| `execDaemonWindowPssKb` | {'int': 5439} |
| `kind` | {'str': 5439} |
| `playwrightServerPssKb` | {'int': 5439} |
| `playwrightWorkerPssKb` | {'int': 5439} |
| `sandHostPssKb` | {'int': 5439} |
| `sessionSyncPssKb` | {'int': 5439} |
| `supervisorPssKb` | {'int': 5439} |
| `uaGovernorPssKb` | {'int': 5439} |
| `unrecognizedNodeProcesses` | {'int': 5439} |
| `unrecognizedNodePssKb` | {'int': 5439} |
| `webBotAuthPssKb` | {'int': 5439} |
| `windowRouterPssKb` | {'int': 5439} |
| `xfcePanelPssKb` | {'int': 5439} |
| `xvfbPssKb` | {'int': 5439} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1212} |
| `kind` | {'str': 1212} |
| `source` | {'str': 1212} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5439 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
