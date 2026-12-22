# sandbox_telemetry_parse — 2026-12-22 23:33:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7997387 lines=17355
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7801 |
| `process_role_sample` | 7801 |
| `store_fuse_start` | 1741 |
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
| `chromeBrowserPssKb` | {'int': 7801} |
| `chromeGpuPssKb` | {'int': 7801} |
| `chromeOtherPssKb` | {'int': 7801} |
| `chromeProcesses` | {'int': 7801} |
| `chromeProfiles` | {'int': 7801} |
| `chromeRendererMaxPssKb` | {'int': 7801} |
| `chromeRendererPssKb` | {'int': 7801} |
| `chromeRenderers` | {'int': 7801} |
| `chromeTabs` | {'int': 7801} |
| `chromeTabsProbedProfiles` | {'int': 7801} |
| `chromeUtilityPssKb` | {'int': 7801} |
| `desktopPssKb` | {'int': 7801} |
| `hostPssKb` | {'int': 7801} |
| `kind` | {'str': 7801} |
| `memAvailableKb` | {'int': 7801} |
| `memTotalKb` | {'int': 7801} |
| `otherPssKb` | {'int': 7801} |
| `processes` | {'int': 7801} |
| `pssFallbackProcesses` | {'int': 7801} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7801} |
| `boundedLogPssKb` | {'int': 7801} |
| `boxNodeOtherPssKb` | {'int': 7801} |
| `cookiePersistPssKb` | {'int': 7801} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7801} |
| `execDaemonWindowProcesses` | {'int': 7801} |
| `execDaemonWindowPssKb` | {'int': 7801} |
| `kind` | {'str': 7801} |
| `playwrightServerPssKb` | {'int': 7801} |
| `playwrightWorkerPssKb` | {'int': 7801} |
| `sandHostPssKb` | {'int': 7801} |
| `sessionSyncPssKb` | {'int': 7801} |
| `supervisorPssKb` | {'int': 7801} |
| `uaGovernorPssKb` | {'int': 7801} |
| `unrecognizedNodeProcesses` | {'int': 7801} |
| `unrecognizedNodePssKb` | {'int': 7801} |
| `webBotAuthPssKb` | {'int': 7801} |
| `windowRouterPssKb` | {'int': 7801} |
| `xfcePanelPssKb` | {'int': 7801} |
| `xvfbPssKb` | {'int': 7801} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1741} |
| `kind` | {'str': 1741} |
| `source` | {'str': 1741} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7801 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
