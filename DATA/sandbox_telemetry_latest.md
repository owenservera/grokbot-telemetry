# sandbox_telemetry_parse — 2026-12-19 00:47:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6303066 lines=13679
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6148 |
| `process_role_sample` | 6148 |
| `store_fuse_start` | 1373 |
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
| `chromeBrowserPssKb` | {'int': 6148} |
| `chromeGpuPssKb` | {'int': 6148} |
| `chromeOtherPssKb` | {'int': 6148} |
| `chromeProcesses` | {'int': 6148} |
| `chromeProfiles` | {'int': 6148} |
| `chromeRendererMaxPssKb` | {'int': 6148} |
| `chromeRendererPssKb` | {'int': 6148} |
| `chromeRenderers` | {'int': 6148} |
| `chromeTabs` | {'int': 6148} |
| `chromeTabsProbedProfiles` | {'int': 6148} |
| `chromeUtilityPssKb` | {'int': 6148} |
| `desktopPssKb` | {'int': 6148} |
| `hostPssKb` | {'int': 6148} |
| `kind` | {'str': 6148} |
| `memAvailableKb` | {'int': 6148} |
| `memTotalKb` | {'int': 6148} |
| `otherPssKb` | {'int': 6148} |
| `processes` | {'int': 6148} |
| `pssFallbackProcesses` | {'int': 6148} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6148} |
| `boundedLogPssKb` | {'int': 6148} |
| `boxNodeOtherPssKb` | {'int': 6148} |
| `cookiePersistPssKb` | {'int': 6148} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6148} |
| `execDaemonWindowProcesses` | {'int': 6148} |
| `execDaemonWindowPssKb` | {'int': 6148} |
| `kind` | {'str': 6148} |
| `playwrightServerPssKb` | {'int': 6148} |
| `playwrightWorkerPssKb` | {'int': 6148} |
| `sandHostPssKb` | {'int': 6148} |
| `sessionSyncPssKb` | {'int': 6148} |
| `supervisorPssKb` | {'int': 6148} |
| `uaGovernorPssKb` | {'int': 6148} |
| `unrecognizedNodeProcesses` | {'int': 6148} |
| `unrecognizedNodePssKb` | {'int': 6148} |
| `webBotAuthPssKb` | {'int': 6148} |
| `windowRouterPssKb` | {'int': 6148} |
| `xfcePanelPssKb` | {'int': 6148} |
| `xvfbPssKb` | {'int': 6148} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1373} |
| `kind` | {'str': 1373} |
| `source` | {'str': 1373} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6148 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
