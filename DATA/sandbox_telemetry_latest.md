# sandbox_telemetry_parse — 2026-12-16 14:21:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3705235 lines=8092
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3612 |
| `process_role_sample` | 3612 |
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
| `chromeBrowserPssKb` | {'int': 3612} |
| `chromeGpuPssKb` | {'int': 3612} |
| `chromeOtherPssKb` | {'int': 3612} |
| `chromeProcesses` | {'int': 3612} |
| `chromeProfiles` | {'int': 3612} |
| `chromeRendererMaxPssKb` | {'int': 3612} |
| `chromeRendererPssKb` | {'int': 3612} |
| `chromeRenderers` | {'int': 3612} |
| `chromeTabs` | {'int': 3612} |
| `chromeTabsProbedProfiles` | {'int': 3612} |
| `chromeUtilityPssKb` | {'int': 3612} |
| `desktopPssKb` | {'int': 3612} |
| `hostPssKb` | {'int': 3612} |
| `kind` | {'str': 3612} |
| `memAvailableKb` | {'int': 3612} |
| `memTotalKb` | {'int': 3612} |
| `otherPssKb` | {'int': 3612} |
| `processes` | {'int': 3612} |
| `pssFallbackProcesses` | {'int': 3612} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3612} |
| `boundedLogPssKb` | {'int': 3612} |
| `boxNodeOtherPssKb` | {'int': 3612} |
| `cookiePersistPssKb` | {'int': 3612} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3612} |
| `execDaemonWindowProcesses` | {'int': 3612} |
| `execDaemonWindowPssKb` | {'int': 3612} |
| `kind` | {'str': 3612} |
| `playwrightServerPssKb` | {'int': 3612} |
| `playwrightWorkerPssKb` | {'int': 3612} |
| `sandHostPssKb` | {'int': 3612} |
| `sessionSyncPssKb` | {'int': 3612} |
| `supervisorPssKb` | {'int': 3612} |
| `uaGovernorPssKb` | {'int': 3612} |
| `unrecognizedNodeProcesses` | {'int': 3612} |
| `unrecognizedNodePssKb` | {'int': 3612} |
| `webBotAuthPssKb` | {'int': 3612} |
| `windowRouterPssKb` | {'int': 3612} |
| `xfcePanelPssKb` | {'int': 3612} |
| `xvfbPssKb` | {'int': 3612} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 858} |
| `kind` | {'str': 858} |
| `source` | {'str': 858} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3612 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
