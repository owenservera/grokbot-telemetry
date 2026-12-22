# sandbox_telemetry_parse — 2026-12-23 00:24:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8031273 lines=17428
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7834 |
| `process_role_sample` | 7834 |
| `store_fuse_start` | 1748 |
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
| `chromeBrowserPssKb` | {'int': 7834} |
| `chromeGpuPssKb` | {'int': 7834} |
| `chromeOtherPssKb` | {'int': 7834} |
| `chromeProcesses` | {'int': 7834} |
| `chromeProfiles` | {'int': 7834} |
| `chromeRendererMaxPssKb` | {'int': 7834} |
| `chromeRendererPssKb` | {'int': 7834} |
| `chromeRenderers` | {'int': 7834} |
| `chromeTabs` | {'int': 7834} |
| `chromeTabsProbedProfiles` | {'int': 7834} |
| `chromeUtilityPssKb` | {'int': 7834} |
| `desktopPssKb` | {'int': 7834} |
| `hostPssKb` | {'int': 7834} |
| `kind` | {'str': 7834} |
| `memAvailableKb` | {'int': 7834} |
| `memTotalKb` | {'int': 7834} |
| `otherPssKb` | {'int': 7834} |
| `processes` | {'int': 7834} |
| `pssFallbackProcesses` | {'int': 7834} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7834} |
| `boundedLogPssKb` | {'int': 7834} |
| `boxNodeOtherPssKb` | {'int': 7834} |
| `cookiePersistPssKb` | {'int': 7834} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7834} |
| `execDaemonWindowProcesses` | {'int': 7834} |
| `execDaemonWindowPssKb` | {'int': 7834} |
| `kind` | {'str': 7834} |
| `playwrightServerPssKb` | {'int': 7834} |
| `playwrightWorkerPssKb` | {'int': 7834} |
| `sandHostPssKb` | {'int': 7834} |
| `sessionSyncPssKb` | {'int': 7834} |
| `supervisorPssKb` | {'int': 7834} |
| `uaGovernorPssKb` | {'int': 7834} |
| `unrecognizedNodeProcesses` | {'int': 7834} |
| `unrecognizedNodePssKb` | {'int': 7834} |
| `webBotAuthPssKb` | {'int': 7834} |
| `windowRouterPssKb` | {'int': 7834} |
| `xfcePanelPssKb` | {'int': 7834} |
| `xvfbPssKb` | {'int': 7834} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1748} |
| `kind` | {'str': 1748} |
| `source` | {'str': 1748} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7834 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
