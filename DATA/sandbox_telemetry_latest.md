# sandbox_telemetry_parse — 2026-12-19 03:22:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6422239 lines=13933
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6265 |
| `process_role_sample` | 6265 |
| `store_fuse_start` | 1393 |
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
| `chromeBrowserPssKb` | {'int': 6265} |
| `chromeGpuPssKb` | {'int': 6265} |
| `chromeOtherPssKb` | {'int': 6265} |
| `chromeProcesses` | {'int': 6265} |
| `chromeProfiles` | {'int': 6265} |
| `chromeRendererMaxPssKb` | {'int': 6265} |
| `chromeRendererPssKb` | {'int': 6265} |
| `chromeRenderers` | {'int': 6265} |
| `chromeTabs` | {'int': 6265} |
| `chromeTabsProbedProfiles` | {'int': 6265} |
| `chromeUtilityPssKb` | {'int': 6265} |
| `desktopPssKb` | {'int': 6265} |
| `hostPssKb` | {'int': 6265} |
| `kind` | {'str': 6265} |
| `memAvailableKb` | {'int': 6265} |
| `memTotalKb` | {'int': 6265} |
| `otherPssKb` | {'int': 6265} |
| `processes` | {'int': 6265} |
| `pssFallbackProcesses` | {'int': 6265} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6265} |
| `boundedLogPssKb` | {'int': 6265} |
| `boxNodeOtherPssKb` | {'int': 6265} |
| `cookiePersistPssKb` | {'int': 6265} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6265} |
| `execDaemonWindowProcesses` | {'int': 6265} |
| `execDaemonWindowPssKb` | {'int': 6265} |
| `kind` | {'str': 6265} |
| `playwrightServerPssKb` | {'int': 6265} |
| `playwrightWorkerPssKb` | {'int': 6265} |
| `sandHostPssKb` | {'int': 6265} |
| `sessionSyncPssKb` | {'int': 6265} |
| `supervisorPssKb` | {'int': 6265} |
| `uaGovernorPssKb` | {'int': 6265} |
| `unrecognizedNodeProcesses` | {'int': 6265} |
| `unrecognizedNodePssKb` | {'int': 6265} |
| `webBotAuthPssKb` | {'int': 6265} |
| `windowRouterPssKb` | {'int': 6265} |
| `xfcePanelPssKb` | {'int': 6265} |
| `xvfbPssKb` | {'int': 6265} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1393} |
| `kind` | {'str': 1393} |
| `source` | {'str': 1393} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6265 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
