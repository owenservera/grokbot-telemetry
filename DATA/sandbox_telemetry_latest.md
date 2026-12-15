# sandbox_telemetry_parse — 2026-12-15 03:30:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2199619 lines=4834
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2147 |
| `process_role_sample` | 2147 |
| `store_fuse_start` | 532 |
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
| `chromeBrowserPssKb` | {'int': 2147} |
| `chromeGpuPssKb` | {'int': 2147} |
| `chromeOtherPssKb` | {'int': 2147} |
| `chromeProcesses` | {'int': 2147} |
| `chromeProfiles` | {'int': 2147} |
| `chromeRendererMaxPssKb` | {'int': 2147} |
| `chromeRendererPssKb` | {'int': 2147} |
| `chromeRenderers` | {'int': 2147} |
| `chromeTabs` | {'int': 2147} |
| `chromeTabsProbedProfiles` | {'int': 2147} |
| `chromeUtilityPssKb` | {'int': 2147} |
| `desktopPssKb` | {'int': 2147} |
| `hostPssKb` | {'int': 2147} |
| `kind` | {'str': 2147} |
| `memAvailableKb` | {'int': 2147} |
| `memTotalKb` | {'int': 2147} |
| `otherPssKb` | {'int': 2147} |
| `processes` | {'int': 2147} |
| `pssFallbackProcesses` | {'int': 2147} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2147} |
| `boundedLogPssKb` | {'int': 2147} |
| `boxNodeOtherPssKb` | {'int': 2147} |
| `cookiePersistPssKb` | {'int': 2147} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2147} |
| `execDaemonWindowProcesses` | {'int': 2147} |
| `execDaemonWindowPssKb` | {'int': 2147} |
| `kind` | {'str': 2147} |
| `playwrightServerPssKb` | {'int': 2147} |
| `playwrightWorkerPssKb` | {'int': 2147} |
| `sandHostPssKb` | {'int': 2147} |
| `sessionSyncPssKb` | {'int': 2147} |
| `supervisorPssKb` | {'int': 2147} |
| `uaGovernorPssKb` | {'int': 2147} |
| `unrecognizedNodeProcesses` | {'int': 2147} |
| `unrecognizedNodePssKb` | {'int': 2147} |
| `webBotAuthPssKb` | {'int': 2147} |
| `windowRouterPssKb` | {'int': 2147} |
| `xfcePanelPssKb` | {'int': 2147} |
| `xvfbPssKb` | {'int': 2147} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 532} |
| `kind` | {'str': 532} |
| `source` | {'str': 532} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2147 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
