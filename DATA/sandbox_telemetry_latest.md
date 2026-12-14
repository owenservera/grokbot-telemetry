# sandbox_telemetry_parse — 2026-12-14 23:37:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2030469 lines=4471
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1982 |
| `process_role_sample` | 1982 |
| `store_fuse_start` | 499 |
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
| `chromeBrowserPssKb` | {'int': 1982} |
| `chromeGpuPssKb` | {'int': 1982} |
| `chromeOtherPssKb` | {'int': 1982} |
| `chromeProcesses` | {'int': 1982} |
| `chromeProfiles` | {'int': 1982} |
| `chromeRendererMaxPssKb` | {'int': 1982} |
| `chromeRendererPssKb` | {'int': 1982} |
| `chromeRenderers` | {'int': 1982} |
| `chromeTabs` | {'int': 1982} |
| `chromeTabsProbedProfiles` | {'int': 1982} |
| `chromeUtilityPssKb` | {'int': 1982} |
| `desktopPssKb` | {'int': 1982} |
| `hostPssKb` | {'int': 1982} |
| `kind` | {'str': 1982} |
| `memAvailableKb` | {'int': 1982} |
| `memTotalKb` | {'int': 1982} |
| `otherPssKb` | {'int': 1982} |
| `processes` | {'int': 1982} |
| `pssFallbackProcesses` | {'int': 1982} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1982} |
| `boundedLogPssKb` | {'int': 1982} |
| `boxNodeOtherPssKb` | {'int': 1982} |
| `cookiePersistPssKb` | {'int': 1982} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1982} |
| `execDaemonWindowProcesses` | {'int': 1982} |
| `execDaemonWindowPssKb` | {'int': 1982} |
| `kind` | {'str': 1982} |
| `playwrightServerPssKb` | {'int': 1982} |
| `playwrightWorkerPssKb` | {'int': 1982} |
| `sandHostPssKb` | {'int': 1982} |
| `sessionSyncPssKb` | {'int': 1982} |
| `supervisorPssKb` | {'int': 1982} |
| `uaGovernorPssKb` | {'int': 1982} |
| `unrecognizedNodeProcesses` | {'int': 1982} |
| `unrecognizedNodePssKb` | {'int': 1982} |
| `webBotAuthPssKb` | {'int': 1982} |
| `windowRouterPssKb` | {'int': 1982} |
| `xfcePanelPssKb` | {'int': 1982} |
| `xvfbPssKb` | {'int': 1982} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 499} |
| `kind` | {'str': 499} |
| `source` | {'str': 499} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1982 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
