# sandbox_telemetry_parse — 2026-12-16 06:17:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3352387 lines=7338
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3268 |
| `process_role_sample` | 3268 |
| `store_fuse_start` | 792 |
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
| `chromeBrowserPssKb` | {'int': 3268} |
| `chromeGpuPssKb` | {'int': 3268} |
| `chromeOtherPssKb` | {'int': 3268} |
| `chromeProcesses` | {'int': 3268} |
| `chromeProfiles` | {'int': 3268} |
| `chromeRendererMaxPssKb` | {'int': 3268} |
| `chromeRendererPssKb` | {'int': 3268} |
| `chromeRenderers` | {'int': 3268} |
| `chromeTabs` | {'int': 3268} |
| `chromeTabsProbedProfiles` | {'int': 3268} |
| `chromeUtilityPssKb` | {'int': 3268} |
| `desktopPssKb` | {'int': 3268} |
| `hostPssKb` | {'int': 3268} |
| `kind` | {'str': 3268} |
| `memAvailableKb` | {'int': 3268} |
| `memTotalKb` | {'int': 3268} |
| `otherPssKb` | {'int': 3268} |
| `processes` | {'int': 3268} |
| `pssFallbackProcesses` | {'int': 3268} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3268} |
| `boundedLogPssKb` | {'int': 3268} |
| `boxNodeOtherPssKb` | {'int': 3268} |
| `cookiePersistPssKb` | {'int': 3268} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3268} |
| `execDaemonWindowProcesses` | {'int': 3268} |
| `execDaemonWindowPssKb` | {'int': 3268} |
| `kind` | {'str': 3268} |
| `playwrightServerPssKb` | {'int': 3268} |
| `playwrightWorkerPssKb` | {'int': 3268} |
| `sandHostPssKb` | {'int': 3268} |
| `sessionSyncPssKb` | {'int': 3268} |
| `supervisorPssKb` | {'int': 3268} |
| `uaGovernorPssKb` | {'int': 3268} |
| `unrecognizedNodeProcesses` | {'int': 3268} |
| `unrecognizedNodePssKb` | {'int': 3268} |
| `webBotAuthPssKb` | {'int': 3268} |
| `windowRouterPssKb` | {'int': 3268} |
| `xfcePanelPssKb` | {'int': 3268} |
| `xvfbPssKb` | {'int': 3268} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 792} |
| `kind` | {'str': 792} |
| `source` | {'str': 792} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3268 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
