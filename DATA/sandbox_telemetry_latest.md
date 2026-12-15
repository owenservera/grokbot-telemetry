# sandbox_telemetry_parse — 2026-12-16 00:06:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3096927 lines=6780
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3020 |
| `process_role_sample` | 3020 |
| `store_fuse_start` | 730 |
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
| `chromeBrowserPssKb` | {'int': 3020} |
| `chromeGpuPssKb` | {'int': 3020} |
| `chromeOtherPssKb` | {'int': 3020} |
| `chromeProcesses` | {'int': 3020} |
| `chromeProfiles` | {'int': 3020} |
| `chromeRendererMaxPssKb` | {'int': 3020} |
| `chromeRendererPssKb` | {'int': 3020} |
| `chromeRenderers` | {'int': 3020} |
| `chromeTabs` | {'int': 3020} |
| `chromeTabsProbedProfiles` | {'int': 3020} |
| `chromeUtilityPssKb` | {'int': 3020} |
| `desktopPssKb` | {'int': 3020} |
| `hostPssKb` | {'int': 3020} |
| `kind` | {'str': 3020} |
| `memAvailableKb` | {'int': 3020} |
| `memTotalKb` | {'int': 3020} |
| `otherPssKb` | {'int': 3020} |
| `processes` | {'int': 3020} |
| `pssFallbackProcesses` | {'int': 3020} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3020} |
| `boundedLogPssKb` | {'int': 3020} |
| `boxNodeOtherPssKb` | {'int': 3020} |
| `cookiePersistPssKb` | {'int': 3020} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3020} |
| `execDaemonWindowProcesses` | {'int': 3020} |
| `execDaemonWindowPssKb` | {'int': 3020} |
| `kind` | {'str': 3020} |
| `playwrightServerPssKb` | {'int': 3020} |
| `playwrightWorkerPssKb` | {'int': 3020} |
| `sandHostPssKb` | {'int': 3020} |
| `sessionSyncPssKb` | {'int': 3020} |
| `supervisorPssKb` | {'int': 3020} |
| `uaGovernorPssKb` | {'int': 3020} |
| `unrecognizedNodeProcesses` | {'int': 3020} |
| `unrecognizedNodePssKb` | {'int': 3020} |
| `webBotAuthPssKb` | {'int': 3020} |
| `windowRouterPssKb` | {'int': 3020} |
| `xfcePanelPssKb` | {'int': 3020} |
| `xvfbPssKb` | {'int': 3020} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 730} |
| `kind` | {'str': 730} |
| `source` | {'str': 730} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3020 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
