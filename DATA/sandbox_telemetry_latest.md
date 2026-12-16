# sandbox_telemetry_parse — 2026-12-16 10:18:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3532630 lines=7720
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3444 |
| `process_role_sample` | 3444 |
| `store_fuse_start` | 822 |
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
| `chromeBrowserPssKb` | {'int': 3444} |
| `chromeGpuPssKb` | {'int': 3444} |
| `chromeOtherPssKb` | {'int': 3444} |
| `chromeProcesses` | {'int': 3444} |
| `chromeProfiles` | {'int': 3444} |
| `chromeRendererMaxPssKb` | {'int': 3444} |
| `chromeRendererPssKb` | {'int': 3444} |
| `chromeRenderers` | {'int': 3444} |
| `chromeTabs` | {'int': 3444} |
| `chromeTabsProbedProfiles` | {'int': 3444} |
| `chromeUtilityPssKb` | {'int': 3444} |
| `desktopPssKb` | {'int': 3444} |
| `hostPssKb` | {'int': 3444} |
| `kind` | {'str': 3444} |
| `memAvailableKb` | {'int': 3444} |
| `memTotalKb` | {'int': 3444} |
| `otherPssKb` | {'int': 3444} |
| `processes` | {'int': 3444} |
| `pssFallbackProcesses` | {'int': 3444} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3444} |
| `boundedLogPssKb` | {'int': 3444} |
| `boxNodeOtherPssKb` | {'int': 3444} |
| `cookiePersistPssKb` | {'int': 3444} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3444} |
| `execDaemonWindowProcesses` | {'int': 3444} |
| `execDaemonWindowPssKb` | {'int': 3444} |
| `kind` | {'str': 3444} |
| `playwrightServerPssKb` | {'int': 3444} |
| `playwrightWorkerPssKb` | {'int': 3444} |
| `sandHostPssKb` | {'int': 3444} |
| `sessionSyncPssKb` | {'int': 3444} |
| `supervisorPssKb` | {'int': 3444} |
| `uaGovernorPssKb` | {'int': 3444} |
| `unrecognizedNodeProcesses` | {'int': 3444} |
| `unrecognizedNodePssKb` | {'int': 3444} |
| `webBotAuthPssKb` | {'int': 3444} |
| `windowRouterPssKb` | {'int': 3444} |
| `xfcePanelPssKb` | {'int': 3444} |
| `xvfbPssKb` | {'int': 3444} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 822} |
| `kind` | {'str': 822} |
| `source` | {'str': 822} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3444 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
