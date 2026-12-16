# sandbox_telemetry_parse — 2026-12-16 14:25:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3710294 lines=8102
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3617 |
| `process_role_sample` | 3617 |
| `store_fuse_start` | 858 |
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
| `chromeBrowserPssKb` | {'int': 3617} |
| `chromeGpuPssKb` | {'int': 3617} |
| `chromeOtherPssKb` | {'int': 3617} |
| `chromeProcesses` | {'int': 3617} |
| `chromeProfiles` | {'int': 3617} |
| `chromeRendererMaxPssKb` | {'int': 3617} |
| `chromeRendererPssKb` | {'int': 3617} |
| `chromeRenderers` | {'int': 3617} |
| `chromeTabs` | {'int': 3617} |
| `chromeTabsProbedProfiles` | {'int': 3617} |
| `chromeUtilityPssKb` | {'int': 3617} |
| `desktopPssKb` | {'int': 3617} |
| `hostPssKb` | {'int': 3617} |
| `kind` | {'str': 3617} |
| `memAvailableKb` | {'int': 3617} |
| `memTotalKb` | {'int': 3617} |
| `otherPssKb` | {'int': 3617} |
| `processes` | {'int': 3617} |
| `pssFallbackProcesses` | {'int': 3617} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3617} |
| `boundedLogPssKb` | {'int': 3617} |
| `boxNodeOtherPssKb` | {'int': 3617} |
| `cookiePersistPssKb` | {'int': 3617} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3617} |
| `execDaemonWindowProcesses` | {'int': 3617} |
| `execDaemonWindowPssKb` | {'int': 3617} |
| `kind` | {'str': 3617} |
| `playwrightServerPssKb` | {'int': 3617} |
| `playwrightWorkerPssKb` | {'int': 3617} |
| `sandHostPssKb` | {'int': 3617} |
| `sessionSyncPssKb` | {'int': 3617} |
| `supervisorPssKb` | {'int': 3617} |
| `uaGovernorPssKb` | {'int': 3617} |
| `unrecognizedNodeProcesses` | {'int': 3617} |
| `unrecognizedNodePssKb` | {'int': 3617} |
| `webBotAuthPssKb` | {'int': 3617} |
| `windowRouterPssKb` | {'int': 3617} |
| `xfcePanelPssKb` | {'int': 3617} |
| `xvfbPssKb` | {'int': 3617} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 858} |
| `kind` | {'str': 858} |
| `source` | {'str': 858} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3617 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
