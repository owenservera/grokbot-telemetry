# sandbox_telemetry_parse — 2026-12-15 03:08:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2186113 lines=4803
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2134 |
| `process_role_sample` | 2134 |
| `store_fuse_start` | 527 |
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
| `chromeBrowserPssKb` | {'int': 2134} |
| `chromeGpuPssKb` | {'int': 2134} |
| `chromeOtherPssKb` | {'int': 2134} |
| `chromeProcesses` | {'int': 2134} |
| `chromeProfiles` | {'int': 2134} |
| `chromeRendererMaxPssKb` | {'int': 2134} |
| `chromeRendererPssKb` | {'int': 2134} |
| `chromeRenderers` | {'int': 2134} |
| `chromeTabs` | {'int': 2134} |
| `chromeTabsProbedProfiles` | {'int': 2134} |
| `chromeUtilityPssKb` | {'int': 2134} |
| `desktopPssKb` | {'int': 2134} |
| `hostPssKb` | {'int': 2134} |
| `kind` | {'str': 2134} |
| `memAvailableKb` | {'int': 2134} |
| `memTotalKb` | {'int': 2134} |
| `otherPssKb` | {'int': 2134} |
| `processes` | {'int': 2134} |
| `pssFallbackProcesses` | {'int': 2134} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2134} |
| `boundedLogPssKb` | {'int': 2134} |
| `boxNodeOtherPssKb` | {'int': 2134} |
| `cookiePersistPssKb` | {'int': 2134} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2134} |
| `execDaemonWindowProcesses` | {'int': 2134} |
| `execDaemonWindowPssKb` | {'int': 2134} |
| `kind` | {'str': 2134} |
| `playwrightServerPssKb` | {'int': 2134} |
| `playwrightWorkerPssKb` | {'int': 2134} |
| `sandHostPssKb` | {'int': 2134} |
| `sessionSyncPssKb` | {'int': 2134} |
| `supervisorPssKb` | {'int': 2134} |
| `uaGovernorPssKb` | {'int': 2134} |
| `unrecognizedNodeProcesses` | {'int': 2134} |
| `unrecognizedNodePssKb` | {'int': 2134} |
| `webBotAuthPssKb` | {'int': 2134} |
| `windowRouterPssKb` | {'int': 2134} |
| `xfcePanelPssKb` | {'int': 2134} |
| `xvfbPssKb` | {'int': 2134} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 527} |
| `kind` | {'str': 527} |
| `source` | {'str': 527} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2134 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
