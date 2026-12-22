# sandbox_telemetry_parse — 2026-12-22 15:30:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7676889 lines=16653
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7490 |
| `process_role_sample` | 7490 |
| `store_fuse_start` | 1661 |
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
| `chromeBrowserPssKb` | {'int': 7490} |
| `chromeGpuPssKb` | {'int': 7490} |
| `chromeOtherPssKb` | {'int': 7490} |
| `chromeProcesses` | {'int': 7490} |
| `chromeProfiles` | {'int': 7490} |
| `chromeRendererMaxPssKb` | {'int': 7490} |
| `chromeRendererPssKb` | {'int': 7490} |
| `chromeRenderers` | {'int': 7490} |
| `chromeTabs` | {'int': 7490} |
| `chromeTabsProbedProfiles` | {'int': 7490} |
| `chromeUtilityPssKb` | {'int': 7490} |
| `desktopPssKb` | {'int': 7490} |
| `hostPssKb` | {'int': 7490} |
| `kind` | {'str': 7490} |
| `memAvailableKb` | {'int': 7490} |
| `memTotalKb` | {'int': 7490} |
| `otherPssKb` | {'int': 7490} |
| `processes` | {'int': 7490} |
| `pssFallbackProcesses` | {'int': 7490} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7490} |
| `boundedLogPssKb` | {'int': 7490} |
| `boxNodeOtherPssKb` | {'int': 7490} |
| `cookiePersistPssKb` | {'int': 7490} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7490} |
| `execDaemonWindowProcesses` | {'int': 7490} |
| `execDaemonWindowPssKb` | {'int': 7490} |
| `kind` | {'str': 7490} |
| `playwrightServerPssKb` | {'int': 7490} |
| `playwrightWorkerPssKb` | {'int': 7490} |
| `sandHostPssKb` | {'int': 7490} |
| `sessionSyncPssKb` | {'int': 7490} |
| `supervisorPssKb` | {'int': 7490} |
| `uaGovernorPssKb` | {'int': 7490} |
| `unrecognizedNodeProcesses` | {'int': 7490} |
| `unrecognizedNodePssKb` | {'int': 7490} |
| `webBotAuthPssKb` | {'int': 7490} |
| `windowRouterPssKb` | {'int': 7490} |
| `xfcePanelPssKb` | {'int': 7490} |
| `xvfbPssKb` | {'int': 7490} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1661} |
| `kind` | {'str': 1661} |
| `source` | {'str': 1661} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7490 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
