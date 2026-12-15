# sandbox_telemetry_parse — 2026-12-15 22:22:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3022702 lines=6617
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2948 |
| `process_role_sample` | 2948 |
| `store_fuse_start` | 711 |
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
| `chromeBrowserPssKb` | {'int': 2948} |
| `chromeGpuPssKb` | {'int': 2948} |
| `chromeOtherPssKb` | {'int': 2948} |
| `chromeProcesses` | {'int': 2948} |
| `chromeProfiles` | {'int': 2948} |
| `chromeRendererMaxPssKb` | {'int': 2948} |
| `chromeRendererPssKb` | {'int': 2948} |
| `chromeRenderers` | {'int': 2948} |
| `chromeTabs` | {'int': 2948} |
| `chromeTabsProbedProfiles` | {'int': 2948} |
| `chromeUtilityPssKb` | {'int': 2948} |
| `desktopPssKb` | {'int': 2948} |
| `hostPssKb` | {'int': 2948} |
| `kind` | {'str': 2948} |
| `memAvailableKb` | {'int': 2948} |
| `memTotalKb` | {'int': 2948} |
| `otherPssKb` | {'int': 2948} |
| `processes` | {'int': 2948} |
| `pssFallbackProcesses` | {'int': 2948} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2948} |
| `boundedLogPssKb` | {'int': 2948} |
| `boxNodeOtherPssKb` | {'int': 2948} |
| `cookiePersistPssKb` | {'int': 2948} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2948} |
| `execDaemonWindowProcesses` | {'int': 2948} |
| `execDaemonWindowPssKb` | {'int': 2948} |
| `kind` | {'str': 2948} |
| `playwrightServerPssKb` | {'int': 2948} |
| `playwrightWorkerPssKb` | {'int': 2948} |
| `sandHostPssKb` | {'int': 2948} |
| `sessionSyncPssKb` | {'int': 2948} |
| `supervisorPssKb` | {'int': 2948} |
| `uaGovernorPssKb` | {'int': 2948} |
| `unrecognizedNodeProcesses` | {'int': 2948} |
| `unrecognizedNodePssKb` | {'int': 2948} |
| `webBotAuthPssKb` | {'int': 2948} |
| `windowRouterPssKb` | {'int': 2948} |
| `xfcePanelPssKb` | {'int': 2948} |
| `xvfbPssKb` | {'int': 2948} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 711} |
| `kind` | {'str': 711} |
| `source` | {'str': 711} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2948 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
