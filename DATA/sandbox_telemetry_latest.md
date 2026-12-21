# sandbox_telemetry_parse — 2026-12-21 15:14:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6656960 lines=14444
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6494 |
| `process_role_sample` | 6494 |
| `store_fuse_start` | 1444 |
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
| `chromeBrowserPssKb` | {'int': 6494} |
| `chromeGpuPssKb` | {'int': 6494} |
| `chromeOtherPssKb` | {'int': 6494} |
| `chromeProcesses` | {'int': 6494} |
| `chromeProfiles` | {'int': 6494} |
| `chromeRendererMaxPssKb` | {'int': 6494} |
| `chromeRendererPssKb` | {'int': 6494} |
| `chromeRenderers` | {'int': 6494} |
| `chromeTabs` | {'int': 6494} |
| `chromeTabsProbedProfiles` | {'int': 6494} |
| `chromeUtilityPssKb` | {'int': 6494} |
| `desktopPssKb` | {'int': 6494} |
| `hostPssKb` | {'int': 6494} |
| `kind` | {'str': 6494} |
| `memAvailableKb` | {'int': 6494} |
| `memTotalKb` | {'int': 6494} |
| `otherPssKb` | {'int': 6494} |
| `processes` | {'int': 6494} |
| `pssFallbackProcesses` | {'int': 6494} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6494} |
| `boundedLogPssKb` | {'int': 6494} |
| `boxNodeOtherPssKb` | {'int': 6494} |
| `cookiePersistPssKb` | {'int': 6494} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6494} |
| `execDaemonWindowProcesses` | {'int': 6494} |
| `execDaemonWindowPssKb` | {'int': 6494} |
| `kind` | {'str': 6494} |
| `playwrightServerPssKb` | {'int': 6494} |
| `playwrightWorkerPssKb` | {'int': 6494} |
| `sandHostPssKb` | {'int': 6494} |
| `sessionSyncPssKb` | {'int': 6494} |
| `supervisorPssKb` | {'int': 6494} |
| `uaGovernorPssKb` | {'int': 6494} |
| `unrecognizedNodeProcesses` | {'int': 6494} |
| `unrecognizedNodePssKb` | {'int': 6494} |
| `webBotAuthPssKb` | {'int': 6494} |
| `windowRouterPssKb` | {'int': 6494} |
| `xfcePanelPssKb` | {'int': 6494} |
| `xvfbPssKb` | {'int': 6494} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1444} |
| `kind` | {'str': 1444} |
| `source` | {'str': 1444} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6494 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
