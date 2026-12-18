# sandbox_telemetry_parse — 2026-12-18 17:01:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5975645 lines=12966
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5828 |
| `process_role_sample` | 5828 |
| `store_fuse_start` | 1300 |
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
| `chromeBrowserPssKb` | {'int': 5828} |
| `chromeGpuPssKb` | {'int': 5828} |
| `chromeOtherPssKb` | {'int': 5828} |
| `chromeProcesses` | {'int': 5828} |
| `chromeProfiles` | {'int': 5828} |
| `chromeRendererMaxPssKb` | {'int': 5828} |
| `chromeRendererPssKb` | {'int': 5828} |
| `chromeRenderers` | {'int': 5828} |
| `chromeTabs` | {'int': 5828} |
| `chromeTabsProbedProfiles` | {'int': 5828} |
| `chromeUtilityPssKb` | {'int': 5828} |
| `desktopPssKb` | {'int': 5828} |
| `hostPssKb` | {'int': 5828} |
| `kind` | {'str': 5828} |
| `memAvailableKb` | {'int': 5828} |
| `memTotalKb` | {'int': 5828} |
| `otherPssKb` | {'int': 5828} |
| `processes` | {'int': 5828} |
| `pssFallbackProcesses` | {'int': 5828} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5828} |
| `boundedLogPssKb` | {'int': 5828} |
| `boxNodeOtherPssKb` | {'int': 5828} |
| `cookiePersistPssKb` | {'int': 5828} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5828} |
| `execDaemonWindowProcesses` | {'int': 5828} |
| `execDaemonWindowPssKb` | {'int': 5828} |
| `kind` | {'str': 5828} |
| `playwrightServerPssKb` | {'int': 5828} |
| `playwrightWorkerPssKb` | {'int': 5828} |
| `sandHostPssKb` | {'int': 5828} |
| `sessionSyncPssKb` | {'int': 5828} |
| `supervisorPssKb` | {'int': 5828} |
| `uaGovernorPssKb` | {'int': 5828} |
| `unrecognizedNodeProcesses` | {'int': 5828} |
| `unrecognizedNodePssKb` | {'int': 5828} |
| `webBotAuthPssKb` | {'int': 5828} |
| `windowRouterPssKb` | {'int': 5828} |
| `xfcePanelPssKb` | {'int': 5828} |
| `xvfbPssKb` | {'int': 5828} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1300} |
| `kind` | {'str': 1300} |
| `source` | {'str': 1300} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5828 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
