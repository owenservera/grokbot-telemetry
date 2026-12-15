# sandbox_telemetry_parse — 2026-12-15 09:17:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2445437 lines=5370
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2386 |
| `process_role_sample` | 2386 |
| `store_fuse_start` | 590 |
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
| `chromeBrowserPssKb` | {'int': 2386} |
| `chromeGpuPssKb` | {'int': 2386} |
| `chromeOtherPssKb` | {'int': 2386} |
| `chromeProcesses` | {'int': 2386} |
| `chromeProfiles` | {'int': 2386} |
| `chromeRendererMaxPssKb` | {'int': 2386} |
| `chromeRendererPssKb` | {'int': 2386} |
| `chromeRenderers` | {'int': 2386} |
| `chromeTabs` | {'int': 2386} |
| `chromeTabsProbedProfiles` | {'int': 2386} |
| `chromeUtilityPssKb` | {'int': 2386} |
| `desktopPssKb` | {'int': 2386} |
| `hostPssKb` | {'int': 2386} |
| `kind` | {'str': 2386} |
| `memAvailableKb` | {'int': 2386} |
| `memTotalKb` | {'int': 2386} |
| `otherPssKb` | {'int': 2386} |
| `processes` | {'int': 2386} |
| `pssFallbackProcesses` | {'int': 2386} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2386} |
| `boundedLogPssKb` | {'int': 2386} |
| `boxNodeOtherPssKb` | {'int': 2386} |
| `cookiePersistPssKb` | {'int': 2386} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2386} |
| `execDaemonWindowProcesses` | {'int': 2386} |
| `execDaemonWindowPssKb` | {'int': 2386} |
| `kind` | {'str': 2386} |
| `playwrightServerPssKb` | {'int': 2386} |
| `playwrightWorkerPssKb` | {'int': 2386} |
| `sandHostPssKb` | {'int': 2386} |
| `sessionSyncPssKb` | {'int': 2386} |
| `supervisorPssKb` | {'int': 2386} |
| `uaGovernorPssKb` | {'int': 2386} |
| `unrecognizedNodeProcesses` | {'int': 2386} |
| `unrecognizedNodePssKb` | {'int': 2386} |
| `webBotAuthPssKb` | {'int': 2386} |
| `windowRouterPssKb` | {'int': 2386} |
| `xfcePanelPssKb` | {'int': 2386} |
| `xvfbPssKb` | {'int': 2386} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 590} |
| `kind` | {'str': 590} |
| `source` | {'str': 590} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2386 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
