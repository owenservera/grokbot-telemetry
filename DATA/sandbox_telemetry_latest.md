# sandbox_telemetry_parse — 2026-12-22 13:36:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7603759 lines=16493
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7419 |
| `process_role_sample` | 7419 |
| `store_fuse_start` | 1643 |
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
| `chromeBrowserPssKb` | {'int': 7419} |
| `chromeGpuPssKb` | {'int': 7419} |
| `chromeOtherPssKb` | {'int': 7419} |
| `chromeProcesses` | {'int': 7419} |
| `chromeProfiles` | {'int': 7419} |
| `chromeRendererMaxPssKb` | {'int': 7419} |
| `chromeRendererPssKb` | {'int': 7419} |
| `chromeRenderers` | {'int': 7419} |
| `chromeTabs` | {'int': 7419} |
| `chromeTabsProbedProfiles` | {'int': 7419} |
| `chromeUtilityPssKb` | {'int': 7419} |
| `desktopPssKb` | {'int': 7419} |
| `hostPssKb` | {'int': 7419} |
| `kind` | {'str': 7419} |
| `memAvailableKb` | {'int': 7419} |
| `memTotalKb` | {'int': 7419} |
| `otherPssKb` | {'int': 7419} |
| `processes` | {'int': 7419} |
| `pssFallbackProcesses` | {'int': 7419} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7419} |
| `boundedLogPssKb` | {'int': 7419} |
| `boxNodeOtherPssKb` | {'int': 7419} |
| `cookiePersistPssKb` | {'int': 7419} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7419} |
| `execDaemonWindowProcesses` | {'int': 7419} |
| `execDaemonWindowPssKb` | {'int': 7419} |
| `kind` | {'str': 7419} |
| `playwrightServerPssKb` | {'int': 7419} |
| `playwrightWorkerPssKb` | {'int': 7419} |
| `sandHostPssKb` | {'int': 7419} |
| `sessionSyncPssKb` | {'int': 7419} |
| `supervisorPssKb` | {'int': 7419} |
| `uaGovernorPssKb` | {'int': 7419} |
| `unrecognizedNodeProcesses` | {'int': 7419} |
| `unrecognizedNodePssKb` | {'int': 7419} |
| `webBotAuthPssKb` | {'int': 7419} |
| `windowRouterPssKb` | {'int': 7419} |
| `xfcePanelPssKb` | {'int': 7419} |
| `xvfbPssKb` | {'int': 7419} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1643} |
| `kind` | {'str': 1643} |
| `source` | {'str': 1643} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7419 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
