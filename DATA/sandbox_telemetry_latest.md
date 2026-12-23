# sandbox_telemetry_parse — 2026-12-23 01:02:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8060041 lines=17490
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7862 |
| `process_role_sample` | 7862 |
| `store_fuse_start` | 1754 |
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
| `chromeBrowserPssKb` | {'int': 7862} |
| `chromeGpuPssKb` | {'int': 7862} |
| `chromeOtherPssKb` | {'int': 7862} |
| `chromeProcesses` | {'int': 7862} |
| `chromeProfiles` | {'int': 7862} |
| `chromeRendererMaxPssKb` | {'int': 7862} |
| `chromeRendererPssKb` | {'int': 7862} |
| `chromeRenderers` | {'int': 7862} |
| `chromeTabs` | {'int': 7862} |
| `chromeTabsProbedProfiles` | {'int': 7862} |
| `chromeUtilityPssKb` | {'int': 7862} |
| `desktopPssKb` | {'int': 7862} |
| `hostPssKb` | {'int': 7862} |
| `kind` | {'str': 7862} |
| `memAvailableKb` | {'int': 7862} |
| `memTotalKb` | {'int': 7862} |
| `otherPssKb` | {'int': 7862} |
| `processes` | {'int': 7862} |
| `pssFallbackProcesses` | {'int': 7862} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7862} |
| `boundedLogPssKb` | {'int': 7862} |
| `boxNodeOtherPssKb` | {'int': 7862} |
| `cookiePersistPssKb` | {'int': 7862} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7862} |
| `execDaemonWindowProcesses` | {'int': 7862} |
| `execDaemonWindowPssKb` | {'int': 7862} |
| `kind` | {'str': 7862} |
| `playwrightServerPssKb` | {'int': 7862} |
| `playwrightWorkerPssKb` | {'int': 7862} |
| `sandHostPssKb` | {'int': 7862} |
| `sessionSyncPssKb` | {'int': 7862} |
| `supervisorPssKb` | {'int': 7862} |
| `uaGovernorPssKb` | {'int': 7862} |
| `unrecognizedNodeProcesses` | {'int': 7862} |
| `unrecognizedNodePssKb` | {'int': 7862} |
| `webBotAuthPssKb` | {'int': 7862} |
| `windowRouterPssKb` | {'int': 7862} |
| `xfcePanelPssKb` | {'int': 7862} |
| `xvfbPssKb` | {'int': 7862} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1754} |
| `kind` | {'str': 1754} |
| `source` | {'str': 1754} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7862 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
