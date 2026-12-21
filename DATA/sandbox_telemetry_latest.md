# sandbox_telemetry_parse — 2026-12-21 16:37:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6721077 lines=14580
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6557 |
| `process_role_sample` | 6557 |
| `store_fuse_start` | 1454 |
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
| `chromeBrowserPssKb` | {'int': 6557} |
| `chromeGpuPssKb` | {'int': 6557} |
| `chromeOtherPssKb` | {'int': 6557} |
| `chromeProcesses` | {'int': 6557} |
| `chromeProfiles` | {'int': 6557} |
| `chromeRendererMaxPssKb` | {'int': 6557} |
| `chromeRendererPssKb` | {'int': 6557} |
| `chromeRenderers` | {'int': 6557} |
| `chromeTabs` | {'int': 6557} |
| `chromeTabsProbedProfiles` | {'int': 6557} |
| `chromeUtilityPssKb` | {'int': 6557} |
| `desktopPssKb` | {'int': 6557} |
| `hostPssKb` | {'int': 6557} |
| `kind` | {'str': 6557} |
| `memAvailableKb` | {'int': 6557} |
| `memTotalKb` | {'int': 6557} |
| `otherPssKb` | {'int': 6557} |
| `processes` | {'int': 6557} |
| `pssFallbackProcesses` | {'int': 6557} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6557} |
| `boundedLogPssKb` | {'int': 6557} |
| `boxNodeOtherPssKb` | {'int': 6557} |
| `cookiePersistPssKb` | {'int': 6557} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6557} |
| `execDaemonWindowProcesses` | {'int': 6557} |
| `execDaemonWindowPssKb` | {'int': 6557} |
| `kind` | {'str': 6557} |
| `playwrightServerPssKb` | {'int': 6557} |
| `playwrightWorkerPssKb` | {'int': 6557} |
| `sandHostPssKb` | {'int': 6557} |
| `sessionSyncPssKb` | {'int': 6557} |
| `supervisorPssKb` | {'int': 6557} |
| `uaGovernorPssKb` | {'int': 6557} |
| `unrecognizedNodeProcesses` | {'int': 6557} |
| `unrecognizedNodePssKb` | {'int': 6557} |
| `webBotAuthPssKb` | {'int': 6557} |
| `windowRouterPssKb` | {'int': 6557} |
| `xfcePanelPssKb` | {'int': 6557} |
| `xvfbPssKb` | {'int': 6557} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1454} |
| `kind` | {'str': 1454} |
| `source` | {'str': 1454} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6557 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
