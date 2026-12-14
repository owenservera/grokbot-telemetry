# sandbox_telemetry_parse — 2026-12-14 21:41:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1946513 lines=4292
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1900 |
| `process_role_sample` | 1900 |
| `store_fuse_start` | 484 |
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
| `chromeBrowserPssKb` | {'int': 1900} |
| `chromeGpuPssKb` | {'int': 1900} |
| `chromeOtherPssKb` | {'int': 1900} |
| `chromeProcesses` | {'int': 1900} |
| `chromeProfiles` | {'int': 1900} |
| `chromeRendererMaxPssKb` | {'int': 1900} |
| `chromeRendererPssKb` | {'int': 1900} |
| `chromeRenderers` | {'int': 1900} |
| `chromeTabs` | {'int': 1900} |
| `chromeTabsProbedProfiles` | {'int': 1900} |
| `chromeUtilityPssKb` | {'int': 1900} |
| `desktopPssKb` | {'int': 1900} |
| `hostPssKb` | {'int': 1900} |
| `kind` | {'str': 1900} |
| `memAvailableKb` | {'int': 1900} |
| `memTotalKb` | {'int': 1900} |
| `otherPssKb` | {'int': 1900} |
| `processes` | {'int': 1900} |
| `pssFallbackProcesses` | {'int': 1900} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1900} |
| `boundedLogPssKb` | {'int': 1900} |
| `boxNodeOtherPssKb` | {'int': 1900} |
| `cookiePersistPssKb` | {'int': 1900} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1900} |
| `execDaemonWindowProcesses` | {'int': 1900} |
| `execDaemonWindowPssKb` | {'int': 1900} |
| `kind` | {'str': 1900} |
| `playwrightServerPssKb` | {'int': 1900} |
| `playwrightWorkerPssKb` | {'int': 1900} |
| `sandHostPssKb` | {'int': 1900} |
| `sessionSyncPssKb` | {'int': 1900} |
| `supervisorPssKb` | {'int': 1900} |
| `uaGovernorPssKb` | {'int': 1900} |
| `unrecognizedNodeProcesses` | {'int': 1900} |
| `unrecognizedNodePssKb` | {'int': 1900} |
| `webBotAuthPssKb` | {'int': 1900} |
| `windowRouterPssKb` | {'int': 1900} |
| `xfcePanelPssKb` | {'int': 1900} |
| `xvfbPssKb` | {'int': 1900} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 484} |
| `kind` | {'str': 484} |
| `source` | {'str': 484} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1900 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
