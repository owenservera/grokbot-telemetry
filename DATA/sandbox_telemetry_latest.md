# sandbox_telemetry_parse — 2026-12-18 23:30:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6249877 lines=13563
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6096 |
| `process_role_sample` | 6096 |
| `store_fuse_start` | 1361 |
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
| `chromeBrowserPssKb` | {'int': 6096} |
| `chromeGpuPssKb` | {'int': 6096} |
| `chromeOtherPssKb` | {'int': 6096} |
| `chromeProcesses` | {'int': 6096} |
| `chromeProfiles` | {'int': 6096} |
| `chromeRendererMaxPssKb` | {'int': 6096} |
| `chromeRendererPssKb` | {'int': 6096} |
| `chromeRenderers` | {'int': 6096} |
| `chromeTabs` | {'int': 6096} |
| `chromeTabsProbedProfiles` | {'int': 6096} |
| `chromeUtilityPssKb` | {'int': 6096} |
| `desktopPssKb` | {'int': 6096} |
| `hostPssKb` | {'int': 6096} |
| `kind` | {'str': 6096} |
| `memAvailableKb` | {'int': 6096} |
| `memTotalKb` | {'int': 6096} |
| `otherPssKb` | {'int': 6096} |
| `processes` | {'int': 6096} |
| `pssFallbackProcesses` | {'int': 6096} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6096} |
| `boundedLogPssKb` | {'int': 6096} |
| `boxNodeOtherPssKb` | {'int': 6096} |
| `cookiePersistPssKb` | {'int': 6096} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6096} |
| `execDaemonWindowProcesses` | {'int': 6096} |
| `execDaemonWindowPssKb` | {'int': 6096} |
| `kind` | {'str': 6096} |
| `playwrightServerPssKb` | {'int': 6096} |
| `playwrightWorkerPssKb` | {'int': 6096} |
| `sandHostPssKb` | {'int': 6096} |
| `sessionSyncPssKb` | {'int': 6096} |
| `supervisorPssKb` | {'int': 6096} |
| `uaGovernorPssKb` | {'int': 6096} |
| `unrecognizedNodeProcesses` | {'int': 6096} |
| `unrecognizedNodePssKb` | {'int': 6096} |
| `webBotAuthPssKb` | {'int': 6096} |
| `windowRouterPssKb` | {'int': 6096} |
| `xfcePanelPssKb` | {'int': 6096} |
| `xvfbPssKb` | {'int': 6096} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1361} |
| `kind` | {'str': 1361} |
| `source` | {'str': 1361} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6096 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
