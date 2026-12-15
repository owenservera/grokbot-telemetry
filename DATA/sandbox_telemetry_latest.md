# sandbox_telemetry_parse — 2026-12-15 21:48:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3000004 lines=6567
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2926 |
| `process_role_sample` | 2926 |
| `store_fuse_start` | 705 |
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
| `chromeBrowserPssKb` | {'int': 2926} |
| `chromeGpuPssKb` | {'int': 2926} |
| `chromeOtherPssKb` | {'int': 2926} |
| `chromeProcesses` | {'int': 2926} |
| `chromeProfiles` | {'int': 2926} |
| `chromeRendererMaxPssKb` | {'int': 2926} |
| `chromeRendererPssKb` | {'int': 2926} |
| `chromeRenderers` | {'int': 2926} |
| `chromeTabs` | {'int': 2926} |
| `chromeTabsProbedProfiles` | {'int': 2926} |
| `chromeUtilityPssKb` | {'int': 2926} |
| `desktopPssKb` | {'int': 2926} |
| `hostPssKb` | {'int': 2926} |
| `kind` | {'str': 2926} |
| `memAvailableKb` | {'int': 2926} |
| `memTotalKb` | {'int': 2926} |
| `otherPssKb` | {'int': 2926} |
| `processes` | {'int': 2926} |
| `pssFallbackProcesses` | {'int': 2926} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2926} |
| `boundedLogPssKb` | {'int': 2926} |
| `boxNodeOtherPssKb` | {'int': 2926} |
| `cookiePersistPssKb` | {'int': 2926} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2926} |
| `execDaemonWindowProcesses` | {'int': 2926} |
| `execDaemonWindowPssKb` | {'int': 2926} |
| `kind` | {'str': 2926} |
| `playwrightServerPssKb` | {'int': 2926} |
| `playwrightWorkerPssKb` | {'int': 2926} |
| `sandHostPssKb` | {'int': 2926} |
| `sessionSyncPssKb` | {'int': 2926} |
| `supervisorPssKb` | {'int': 2926} |
| `uaGovernorPssKb` | {'int': 2926} |
| `unrecognizedNodeProcesses` | {'int': 2926} |
| `unrecognizedNodePssKb` | {'int': 2926} |
| `webBotAuthPssKb` | {'int': 2926} |
| `windowRouterPssKb` | {'int': 2926} |
| `xfcePanelPssKb` | {'int': 2926} |
| `xvfbPssKb` | {'int': 2926} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 705} |
| `kind` | {'str': 705} |
| `source` | {'str': 705} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2926 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
