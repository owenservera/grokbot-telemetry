# sandbox_telemetry_parse — 2026-12-23 02:55:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8136288 lines=17657
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7936 |
| `process_role_sample` | 7936 |
| `store_fuse_start` | 1773 |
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
| `chromeBrowserPssKb` | {'int': 7936} |
| `chromeGpuPssKb` | {'int': 7936} |
| `chromeOtherPssKb` | {'int': 7936} |
| `chromeProcesses` | {'int': 7936} |
| `chromeProfiles` | {'int': 7936} |
| `chromeRendererMaxPssKb` | {'int': 7936} |
| `chromeRendererPssKb` | {'int': 7936} |
| `chromeRenderers` | {'int': 7936} |
| `chromeTabs` | {'int': 7936} |
| `chromeTabsProbedProfiles` | {'int': 7936} |
| `chromeUtilityPssKb` | {'int': 7936} |
| `desktopPssKb` | {'int': 7936} |
| `hostPssKb` | {'int': 7936} |
| `kind` | {'str': 7936} |
| `memAvailableKb` | {'int': 7936} |
| `memTotalKb` | {'int': 7936} |
| `otherPssKb` | {'int': 7936} |
| `processes` | {'int': 7936} |
| `pssFallbackProcesses` | {'int': 7936} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7936} |
| `boundedLogPssKb` | {'int': 7936} |
| `boxNodeOtherPssKb` | {'int': 7936} |
| `cookiePersistPssKb` | {'int': 7936} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7936} |
| `execDaemonWindowProcesses` | {'int': 7936} |
| `execDaemonWindowPssKb` | {'int': 7936} |
| `kind` | {'str': 7936} |
| `playwrightServerPssKb` | {'int': 7936} |
| `playwrightWorkerPssKb` | {'int': 7936} |
| `sandHostPssKb` | {'int': 7936} |
| `sessionSyncPssKb` | {'int': 7936} |
| `supervisorPssKb` | {'int': 7936} |
| `uaGovernorPssKb` | {'int': 7936} |
| `unrecognizedNodeProcesses` | {'int': 7936} |
| `unrecognizedNodePssKb` | {'int': 7936} |
| `webBotAuthPssKb` | {'int': 7936} |
| `windowRouterPssKb` | {'int': 7936} |
| `xfcePanelPssKb` | {'int': 7936} |
| `xvfbPssKb` | {'int': 7936} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1773} |
| `kind` | {'str': 1773} |
| `source` | {'str': 1773} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7936 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
