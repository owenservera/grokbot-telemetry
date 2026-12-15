# sandbox_telemetry_parse — 2026-12-15 03:26:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2196512 lines=4827
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2144 |
| `process_role_sample` | 2144 |
| `store_fuse_start` | 531 |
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
| `chromeBrowserPssKb` | {'int': 2144} |
| `chromeGpuPssKb` | {'int': 2144} |
| `chromeOtherPssKb` | {'int': 2144} |
| `chromeProcesses` | {'int': 2144} |
| `chromeProfiles` | {'int': 2144} |
| `chromeRendererMaxPssKb` | {'int': 2144} |
| `chromeRendererPssKb` | {'int': 2144} |
| `chromeRenderers` | {'int': 2144} |
| `chromeTabs` | {'int': 2144} |
| `chromeTabsProbedProfiles` | {'int': 2144} |
| `chromeUtilityPssKb` | {'int': 2144} |
| `desktopPssKb` | {'int': 2144} |
| `hostPssKb` | {'int': 2144} |
| `kind` | {'str': 2144} |
| `memAvailableKb` | {'int': 2144} |
| `memTotalKb` | {'int': 2144} |
| `otherPssKb` | {'int': 2144} |
| `processes` | {'int': 2144} |
| `pssFallbackProcesses` | {'int': 2144} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2144} |
| `boundedLogPssKb` | {'int': 2144} |
| `boxNodeOtherPssKb` | {'int': 2144} |
| `cookiePersistPssKb` | {'int': 2144} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2144} |
| `execDaemonWindowProcesses` | {'int': 2144} |
| `execDaemonWindowPssKb` | {'int': 2144} |
| `kind` | {'str': 2144} |
| `playwrightServerPssKb` | {'int': 2144} |
| `playwrightWorkerPssKb` | {'int': 2144} |
| `sandHostPssKb` | {'int': 2144} |
| `sessionSyncPssKb` | {'int': 2144} |
| `supervisorPssKb` | {'int': 2144} |
| `uaGovernorPssKb` | {'int': 2144} |
| `unrecognizedNodeProcesses` | {'int': 2144} |
| `unrecognizedNodePssKb` | {'int': 2144} |
| `webBotAuthPssKb` | {'int': 2144} |
| `windowRouterPssKb` | {'int': 2144} |
| `xfcePanelPssKb` | {'int': 2144} |
| `xvfbPssKb` | {'int': 2144} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 531} |
| `kind` | {'str': 531} |
| `source` | {'str': 531} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2144 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
