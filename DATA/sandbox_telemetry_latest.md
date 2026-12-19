# sandbox_telemetry_parse — 2026-12-19 04:16:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6455096 lines=14006
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6297 |
| `process_role_sample` | 6297 |
| `store_fuse_start` | 1402 |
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
| `chromeBrowserPssKb` | {'int': 6297} |
| `chromeGpuPssKb` | {'int': 6297} |
| `chromeOtherPssKb` | {'int': 6297} |
| `chromeProcesses` | {'int': 6297} |
| `chromeProfiles` | {'int': 6297} |
| `chromeRendererMaxPssKb` | {'int': 6297} |
| `chromeRendererPssKb` | {'int': 6297} |
| `chromeRenderers` | {'int': 6297} |
| `chromeTabs` | {'int': 6297} |
| `chromeTabsProbedProfiles` | {'int': 6297} |
| `chromeUtilityPssKb` | {'int': 6297} |
| `desktopPssKb` | {'int': 6297} |
| `hostPssKb` | {'int': 6297} |
| `kind` | {'str': 6297} |
| `memAvailableKb` | {'int': 6297} |
| `memTotalKb` | {'int': 6297} |
| `otherPssKb` | {'int': 6297} |
| `processes` | {'int': 6297} |
| `pssFallbackProcesses` | {'int': 6297} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6297} |
| `boundedLogPssKb` | {'int': 6297} |
| `boxNodeOtherPssKb` | {'int': 6297} |
| `cookiePersistPssKb` | {'int': 6297} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6297} |
| `execDaemonWindowProcesses` | {'int': 6297} |
| `execDaemonWindowPssKb` | {'int': 6297} |
| `kind` | {'str': 6297} |
| `playwrightServerPssKb` | {'int': 6297} |
| `playwrightWorkerPssKb` | {'int': 6297} |
| `sandHostPssKb` | {'int': 6297} |
| `sessionSyncPssKb` | {'int': 6297} |
| `supervisorPssKb` | {'int': 6297} |
| `uaGovernorPssKb` | {'int': 6297} |
| `unrecognizedNodeProcesses` | {'int': 6297} |
| `unrecognizedNodePssKb` | {'int': 6297} |
| `webBotAuthPssKb` | {'int': 6297} |
| `windowRouterPssKb` | {'int': 6297} |
| `xfcePanelPssKb` | {'int': 6297} |
| `xvfbPssKb` | {'int': 6297} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1402} |
| `kind` | {'str': 1402} |
| `source` | {'str': 1402} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6297 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
