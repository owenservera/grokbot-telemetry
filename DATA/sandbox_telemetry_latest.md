# sandbox_telemetry_parse — 2026-12-16 02:52:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3211271 lines=7030
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3131 |
| `process_role_sample` | 3131 |
| `store_fuse_start` | 758 |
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
| `chromeBrowserPssKb` | {'int': 3131} |
| `chromeGpuPssKb` | {'int': 3131} |
| `chromeOtherPssKb` | {'int': 3131} |
| `chromeProcesses` | {'int': 3131} |
| `chromeProfiles` | {'int': 3131} |
| `chromeRendererMaxPssKb` | {'int': 3131} |
| `chromeRendererPssKb` | {'int': 3131} |
| `chromeRenderers` | {'int': 3131} |
| `chromeTabs` | {'int': 3131} |
| `chromeTabsProbedProfiles` | {'int': 3131} |
| `chromeUtilityPssKb` | {'int': 3131} |
| `desktopPssKb` | {'int': 3131} |
| `hostPssKb` | {'int': 3131} |
| `kind` | {'str': 3131} |
| `memAvailableKb` | {'int': 3131} |
| `memTotalKb` | {'int': 3131} |
| `otherPssKb` | {'int': 3131} |
| `processes` | {'int': 3131} |
| `pssFallbackProcesses` | {'int': 3131} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3131} |
| `boundedLogPssKb` | {'int': 3131} |
| `boxNodeOtherPssKb` | {'int': 3131} |
| `cookiePersistPssKb` | {'int': 3131} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3131} |
| `execDaemonWindowProcesses` | {'int': 3131} |
| `execDaemonWindowPssKb` | {'int': 3131} |
| `kind` | {'str': 3131} |
| `playwrightServerPssKb` | {'int': 3131} |
| `playwrightWorkerPssKb` | {'int': 3131} |
| `sandHostPssKb` | {'int': 3131} |
| `sessionSyncPssKb` | {'int': 3131} |
| `supervisorPssKb` | {'int': 3131} |
| `uaGovernorPssKb` | {'int': 3131} |
| `unrecognizedNodeProcesses` | {'int': 3131} |
| `unrecognizedNodePssKb` | {'int': 3131} |
| `webBotAuthPssKb` | {'int': 3131} |
| `windowRouterPssKb` | {'int': 3131} |
| `xfcePanelPssKb` | {'int': 3131} |
| `xvfbPssKb` | {'int': 3131} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 758} |
| `kind` | {'str': 758} |
| `source` | {'str': 758} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3131 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
