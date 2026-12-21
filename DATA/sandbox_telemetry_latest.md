# sandbox_telemetry_parse — 2026-12-21 02:40:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6607482 lines=14335
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6446 |
| `process_role_sample` | 6446 |
| `store_fuse_start` | 1431 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6446} |
| `chromeGpuPssKb` | {'int': 6446} |
| `chromeOtherPssKb` | {'int': 6446} |
| `chromeProcesses` | {'int': 6446} |
| `chromeProfiles` | {'int': 6446} |
| `chromeRendererMaxPssKb` | {'int': 6446} |
| `chromeRendererPssKb` | {'int': 6446} |
| `chromeRenderers` | {'int': 6446} |
| `chromeTabs` | {'int': 6446} |
| `chromeTabsProbedProfiles` | {'int': 6446} |
| `chromeUtilityPssKb` | {'int': 6446} |
| `desktopPssKb` | {'int': 6446} |
| `hostPssKb` | {'int': 6446} |
| `kind` | {'str': 6446} |
| `memAvailableKb` | {'int': 6446} |
| `memTotalKb` | {'int': 6446} |
| `otherPssKb` | {'int': 6446} |
| `processes` | {'int': 6446} |
| `pssFallbackProcesses` | {'int': 6446} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6446} |
| `boundedLogPssKb` | {'int': 6446} |
| `boxNodeOtherPssKb` | {'int': 6446} |
| `cookiePersistPssKb` | {'int': 6446} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6446} |
| `execDaemonWindowProcesses` | {'int': 6446} |
| `execDaemonWindowPssKb` | {'int': 6446} |
| `kind` | {'str': 6446} |
| `playwrightServerPssKb` | {'int': 6446} |
| `playwrightWorkerPssKb` | {'int': 6446} |
| `sandHostPssKb` | {'int': 6446} |
| `sessionSyncPssKb` | {'int': 6446} |
| `supervisorPssKb` | {'int': 6446} |
| `uaGovernorPssKb` | {'int': 6446} |
| `unrecognizedNodeProcesses` | {'int': 6446} |
| `unrecognizedNodePssKb` | {'int': 6446} |
| `webBotAuthPssKb` | {'int': 6446} |
| `windowRouterPssKb` | {'int': 6446} |
| `xfcePanelPssKb` | {'int': 6446} |
| `xvfbPssKb` | {'int': 6446} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1431} |
| `kind` | {'str': 1431} |
| `source` | {'str': 1431} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6446 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
