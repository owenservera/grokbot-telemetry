# sandbox_telemetry_parse — 2026-12-15 09:22:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2448542 lines=5377
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2389 |
| `process_role_sample` | 2389 |
| `store_fuse_start` | 591 |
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
| `chromeBrowserPssKb` | {'int': 2389} |
| `chromeGpuPssKb` | {'int': 2389} |
| `chromeOtherPssKb` | {'int': 2389} |
| `chromeProcesses` | {'int': 2389} |
| `chromeProfiles` | {'int': 2389} |
| `chromeRendererMaxPssKb` | {'int': 2389} |
| `chromeRendererPssKb` | {'int': 2389} |
| `chromeRenderers` | {'int': 2389} |
| `chromeTabs` | {'int': 2389} |
| `chromeTabsProbedProfiles` | {'int': 2389} |
| `chromeUtilityPssKb` | {'int': 2389} |
| `desktopPssKb` | {'int': 2389} |
| `hostPssKb` | {'int': 2389} |
| `kind` | {'str': 2389} |
| `memAvailableKb` | {'int': 2389} |
| `memTotalKb` | {'int': 2389} |
| `otherPssKb` | {'int': 2389} |
| `processes` | {'int': 2389} |
| `pssFallbackProcesses` | {'int': 2389} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2389} |
| `boundedLogPssKb` | {'int': 2389} |
| `boxNodeOtherPssKb` | {'int': 2389} |
| `cookiePersistPssKb` | {'int': 2389} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2389} |
| `execDaemonWindowProcesses` | {'int': 2389} |
| `execDaemonWindowPssKb` | {'int': 2389} |
| `kind` | {'str': 2389} |
| `playwrightServerPssKb` | {'int': 2389} |
| `playwrightWorkerPssKb` | {'int': 2389} |
| `sandHostPssKb` | {'int': 2389} |
| `sessionSyncPssKb` | {'int': 2389} |
| `supervisorPssKb` | {'int': 2389} |
| `uaGovernorPssKb` | {'int': 2389} |
| `unrecognizedNodeProcesses` | {'int': 2389} |
| `unrecognizedNodePssKb` | {'int': 2389} |
| `webBotAuthPssKb` | {'int': 2389} |
| `windowRouterPssKb` | {'int': 2389} |
| `xfcePanelPssKb` | {'int': 2389} |
| `xvfbPssKb` | {'int': 2389} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 591} |
| `kind` | {'str': 591} |
| `source` | {'str': 591} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2389 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
