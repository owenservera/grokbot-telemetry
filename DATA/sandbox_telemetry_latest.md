# sandbox_telemetry_parse — 2026-12-18 02:02:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5338756 lines=11584
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5205 |
| `process_role_sample` | 5205 |
| `store_fuse_start` | 1164 |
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
| `chromeBrowserPssKb` | {'int': 5205} |
| `chromeGpuPssKb` | {'int': 5205} |
| `chromeOtherPssKb` | {'int': 5205} |
| `chromeProcesses` | {'int': 5205} |
| `chromeProfiles` | {'int': 5205} |
| `chromeRendererMaxPssKb` | {'int': 5205} |
| `chromeRendererPssKb` | {'int': 5205} |
| `chromeRenderers` | {'int': 5205} |
| `chromeTabs` | {'int': 5205} |
| `chromeTabsProbedProfiles` | {'int': 5205} |
| `chromeUtilityPssKb` | {'int': 5205} |
| `desktopPssKb` | {'int': 5205} |
| `hostPssKb` | {'int': 5205} |
| `kind` | {'str': 5205} |
| `memAvailableKb` | {'int': 5205} |
| `memTotalKb` | {'int': 5205} |
| `otherPssKb` | {'int': 5205} |
| `processes` | {'int': 5205} |
| `pssFallbackProcesses` | {'int': 5205} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5205} |
| `boundedLogPssKb` | {'int': 5205} |
| `boxNodeOtherPssKb` | {'int': 5205} |
| `cookiePersistPssKb` | {'int': 5205} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5205} |
| `execDaemonWindowProcesses` | {'int': 5205} |
| `execDaemonWindowPssKb` | {'int': 5205} |
| `kind` | {'str': 5205} |
| `playwrightServerPssKb` | {'int': 5205} |
| `playwrightWorkerPssKb` | {'int': 5205} |
| `sandHostPssKb` | {'int': 5205} |
| `sessionSyncPssKb` | {'int': 5205} |
| `supervisorPssKb` | {'int': 5205} |
| `uaGovernorPssKb` | {'int': 5205} |
| `unrecognizedNodeProcesses` | {'int': 5205} |
| `unrecognizedNodePssKb` | {'int': 5205} |
| `webBotAuthPssKb` | {'int': 5205} |
| `windowRouterPssKb` | {'int': 5205} |
| `xfcePanelPssKb` | {'int': 5205} |
| `xvfbPssKb` | {'int': 5205} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1164} |
| `kind` | {'str': 1164} |
| `source` | {'str': 1164} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5205 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
