# sandbox_telemetry_parse — 2026-12-15 12:14:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2576132 lines=5656
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2513 |
| `process_role_sample` | 2513 |
| `store_fuse_start` | 622 |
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
| `chromeBrowserPssKb` | {'int': 2513} |
| `chromeGpuPssKb` | {'int': 2513} |
| `chromeOtherPssKb` | {'int': 2513} |
| `chromeProcesses` | {'int': 2513} |
| `chromeProfiles` | {'int': 2513} |
| `chromeRendererMaxPssKb` | {'int': 2513} |
| `chromeRendererPssKb` | {'int': 2513} |
| `chromeRenderers` | {'int': 2513} |
| `chromeTabs` | {'int': 2513} |
| `chromeTabsProbedProfiles` | {'int': 2513} |
| `chromeUtilityPssKb` | {'int': 2513} |
| `desktopPssKb` | {'int': 2513} |
| `hostPssKb` | {'int': 2513} |
| `kind` | {'str': 2513} |
| `memAvailableKb` | {'int': 2513} |
| `memTotalKb` | {'int': 2513} |
| `otherPssKb` | {'int': 2513} |
| `processes` | {'int': 2513} |
| `pssFallbackProcesses` | {'int': 2513} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2513} |
| `boundedLogPssKb` | {'int': 2513} |
| `boxNodeOtherPssKb` | {'int': 2513} |
| `cookiePersistPssKb` | {'int': 2513} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2513} |
| `execDaemonWindowProcesses` | {'int': 2513} |
| `execDaemonWindowPssKb` | {'int': 2513} |
| `kind` | {'str': 2513} |
| `playwrightServerPssKb` | {'int': 2513} |
| `playwrightWorkerPssKb` | {'int': 2513} |
| `sandHostPssKb` | {'int': 2513} |
| `sessionSyncPssKb` | {'int': 2513} |
| `supervisorPssKb` | {'int': 2513} |
| `uaGovernorPssKb` | {'int': 2513} |
| `unrecognizedNodeProcesses` | {'int': 2513} |
| `unrecognizedNodePssKb` | {'int': 2513} |
| `webBotAuthPssKb` | {'int': 2513} |
| `windowRouterPssKb` | {'int': 2513} |
| `xfcePanelPssKb` | {'int': 2513} |
| `xvfbPssKb` | {'int': 2513} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 622} |
| `kind` | {'str': 622} |
| `source` | {'str': 622} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2513 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
