# sandbox_telemetry_parse — 2026-12-14 20:28:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1901160 lines=4192
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1856 |
| `process_role_sample` | 1856 |
| `store_fuse_start` | 472 |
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
| `chromeBrowserPssKb` | {'int': 1856} |
| `chromeGpuPssKb` | {'int': 1856} |
| `chromeOtherPssKb` | {'int': 1856} |
| `chromeProcesses` | {'int': 1856} |
| `chromeProfiles` | {'int': 1856} |
| `chromeRendererMaxPssKb` | {'int': 1856} |
| `chromeRendererPssKb` | {'int': 1856} |
| `chromeRenderers` | {'int': 1856} |
| `chromeTabs` | {'int': 1856} |
| `chromeTabsProbedProfiles` | {'int': 1856} |
| `chromeUtilityPssKb` | {'int': 1856} |
| `desktopPssKb` | {'int': 1856} |
| `hostPssKb` | {'int': 1856} |
| `kind` | {'str': 1856} |
| `memAvailableKb` | {'int': 1856} |
| `memTotalKb` | {'int': 1856} |
| `otherPssKb` | {'int': 1856} |
| `processes` | {'int': 1856} |
| `pssFallbackProcesses` | {'int': 1856} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1856} |
| `boundedLogPssKb` | {'int': 1856} |
| `boxNodeOtherPssKb` | {'int': 1856} |
| `cookiePersistPssKb` | {'int': 1856} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1856} |
| `execDaemonWindowProcesses` | {'int': 1856} |
| `execDaemonWindowPssKb` | {'int': 1856} |
| `kind` | {'str': 1856} |
| `playwrightServerPssKb` | {'int': 1856} |
| `playwrightWorkerPssKb` | {'int': 1856} |
| `sandHostPssKb` | {'int': 1856} |
| `sessionSyncPssKb` | {'int': 1856} |
| `supervisorPssKb` | {'int': 1856} |
| `uaGovernorPssKb` | {'int': 1856} |
| `unrecognizedNodeProcesses` | {'int': 1856} |
| `unrecognizedNodePssKb` | {'int': 1856} |
| `webBotAuthPssKb` | {'int': 1856} |
| `windowRouterPssKb` | {'int': 1856} |
| `xfcePanelPssKb` | {'int': 1856} |
| `xvfbPssKb` | {'int': 1856} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 472} |
| `kind` | {'str': 472} |
| `source` | {'str': 472} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1856 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
