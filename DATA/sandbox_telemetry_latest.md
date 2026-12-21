# sandbox_telemetry_parse — 2026-12-21 18:27:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6799636 lines=14747
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6634 |
| `process_role_sample` | 6634 |
| `store_fuse_start` | 1467 |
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
| `chromeBrowserPssKb` | {'int': 6634} |
| `chromeGpuPssKb` | {'int': 6634} |
| `chromeOtherPssKb` | {'int': 6634} |
| `chromeProcesses` | {'int': 6634} |
| `chromeProfiles` | {'int': 6634} |
| `chromeRendererMaxPssKb` | {'int': 6634} |
| `chromeRendererPssKb` | {'int': 6634} |
| `chromeRenderers` | {'int': 6634} |
| `chromeTabs` | {'int': 6634} |
| `chromeTabsProbedProfiles` | {'int': 6634} |
| `chromeUtilityPssKb` | {'int': 6634} |
| `desktopPssKb` | {'int': 6634} |
| `hostPssKb` | {'int': 6634} |
| `kind` | {'str': 6634} |
| `memAvailableKb` | {'int': 6634} |
| `memTotalKb` | {'int': 6634} |
| `otherPssKb` | {'int': 6634} |
| `processes` | {'int': 6634} |
| `pssFallbackProcesses` | {'int': 6634} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6634} |
| `boundedLogPssKb` | {'int': 6634} |
| `boxNodeOtherPssKb` | {'int': 6634} |
| `cookiePersistPssKb` | {'int': 6634} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6634} |
| `execDaemonWindowProcesses` | {'int': 6634} |
| `execDaemonWindowPssKb` | {'int': 6634} |
| `kind` | {'str': 6634} |
| `playwrightServerPssKb` | {'int': 6634} |
| `playwrightWorkerPssKb` | {'int': 6634} |
| `sandHostPssKb` | {'int': 6634} |
| `sessionSyncPssKb` | {'int': 6634} |
| `supervisorPssKb` | {'int': 6634} |
| `uaGovernorPssKb` | {'int': 6634} |
| `unrecognizedNodeProcesses` | {'int': 6634} |
| `unrecognizedNodePssKb` | {'int': 6634} |
| `webBotAuthPssKb` | {'int': 6634} |
| `windowRouterPssKb` | {'int': 6634} |
| `xfcePanelPssKb` | {'int': 6634} |
| `xvfbPssKb` | {'int': 6634} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1467} |
| `kind` | {'str': 1467} |
| `source` | {'str': 1467} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6634 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
