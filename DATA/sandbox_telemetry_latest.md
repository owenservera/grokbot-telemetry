# sandbox_telemetry_parse — 2026-12-17 05:14:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4390130 lines=9553
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4280 |
| `process_role_sample` | 4280 |
| `store_fuse_start` | 983 |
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
| `chromeBrowserPssKb` | {'int': 4280} |
| `chromeGpuPssKb` | {'int': 4280} |
| `chromeOtherPssKb` | {'int': 4280} |
| `chromeProcesses` | {'int': 4280} |
| `chromeProfiles` | {'int': 4280} |
| `chromeRendererMaxPssKb` | {'int': 4280} |
| `chromeRendererPssKb` | {'int': 4280} |
| `chromeRenderers` | {'int': 4280} |
| `chromeTabs` | {'int': 4280} |
| `chromeTabsProbedProfiles` | {'int': 4280} |
| `chromeUtilityPssKb` | {'int': 4280} |
| `desktopPssKb` | {'int': 4280} |
| `hostPssKb` | {'int': 4280} |
| `kind` | {'str': 4280} |
| `memAvailableKb` | {'int': 4280} |
| `memTotalKb` | {'int': 4280} |
| `otherPssKb` | {'int': 4280} |
| `processes` | {'int': 4280} |
| `pssFallbackProcesses` | {'int': 4280} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4280} |
| `boundedLogPssKb` | {'int': 4280} |
| `boxNodeOtherPssKb` | {'int': 4280} |
| `cookiePersistPssKb` | {'int': 4280} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4280} |
| `execDaemonWindowProcesses` | {'int': 4280} |
| `execDaemonWindowPssKb` | {'int': 4280} |
| `kind` | {'str': 4280} |
| `playwrightServerPssKb` | {'int': 4280} |
| `playwrightWorkerPssKb` | {'int': 4280} |
| `sandHostPssKb` | {'int': 4280} |
| `sessionSyncPssKb` | {'int': 4280} |
| `supervisorPssKb` | {'int': 4280} |
| `uaGovernorPssKb` | {'int': 4280} |
| `unrecognizedNodeProcesses` | {'int': 4280} |
| `unrecognizedNodePssKb` | {'int': 4280} |
| `webBotAuthPssKb` | {'int': 4280} |
| `windowRouterPssKb` | {'int': 4280} |
| `xfcePanelPssKb` | {'int': 4280} |
| `xvfbPssKb` | {'int': 4280} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 983} |
| `kind` | {'str': 983} |
| `source` | {'str': 983} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4280 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
