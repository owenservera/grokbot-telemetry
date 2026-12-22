# sandbox_telemetry_parse — 2026-12-22 12:56:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7573117 lines=16429
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7389 |
| `process_role_sample` | 7389 |
| `store_fuse_start` | 1639 |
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
| `chromeBrowserPssKb` | {'int': 7389} |
| `chromeGpuPssKb` | {'int': 7389} |
| `chromeOtherPssKb` | {'int': 7389} |
| `chromeProcesses` | {'int': 7389} |
| `chromeProfiles` | {'int': 7389} |
| `chromeRendererMaxPssKb` | {'int': 7389} |
| `chromeRendererPssKb` | {'int': 7389} |
| `chromeRenderers` | {'int': 7389} |
| `chromeTabs` | {'int': 7389} |
| `chromeTabsProbedProfiles` | {'int': 7389} |
| `chromeUtilityPssKb` | {'int': 7389} |
| `desktopPssKb` | {'int': 7389} |
| `hostPssKb` | {'int': 7389} |
| `kind` | {'str': 7389} |
| `memAvailableKb` | {'int': 7389} |
| `memTotalKb` | {'int': 7389} |
| `otherPssKb` | {'int': 7389} |
| `processes` | {'int': 7389} |
| `pssFallbackProcesses` | {'int': 7389} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7389} |
| `boundedLogPssKb` | {'int': 7389} |
| `boxNodeOtherPssKb` | {'int': 7389} |
| `cookiePersistPssKb` | {'int': 7389} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7389} |
| `execDaemonWindowProcesses` | {'int': 7389} |
| `execDaemonWindowPssKb` | {'int': 7389} |
| `kind` | {'str': 7389} |
| `playwrightServerPssKb` | {'int': 7389} |
| `playwrightWorkerPssKb` | {'int': 7389} |
| `sandHostPssKb` | {'int': 7389} |
| `sessionSyncPssKb` | {'int': 7389} |
| `supervisorPssKb` | {'int': 7389} |
| `uaGovernorPssKb` | {'int': 7389} |
| `unrecognizedNodeProcesses` | {'int': 7389} |
| `unrecognizedNodePssKb` | {'int': 7389} |
| `webBotAuthPssKb` | {'int': 7389} |
| `windowRouterPssKb` | {'int': 7389} |
| `xfcePanelPssKb` | {'int': 7389} |
| `xvfbPssKb` | {'int': 7389} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1639} |
| `kind` | {'str': 1639} |
| `source` | {'str': 1639} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7389 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
