# sandbox_telemetry_parse — 2026-12-18 15:32:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5911171 lines=12825
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5765 |
| `process_role_sample` | 5765 |
| `store_fuse_start` | 1285 |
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
| `chromeBrowserPssKb` | {'int': 5765} |
| `chromeGpuPssKb` | {'int': 5765} |
| `chromeOtherPssKb` | {'int': 5765} |
| `chromeProcesses` | {'int': 5765} |
| `chromeProfiles` | {'int': 5765} |
| `chromeRendererMaxPssKb` | {'int': 5765} |
| `chromeRendererPssKb` | {'int': 5765} |
| `chromeRenderers` | {'int': 5765} |
| `chromeTabs` | {'int': 5765} |
| `chromeTabsProbedProfiles` | {'int': 5765} |
| `chromeUtilityPssKb` | {'int': 5765} |
| `desktopPssKb` | {'int': 5765} |
| `hostPssKb` | {'int': 5765} |
| `kind` | {'str': 5765} |
| `memAvailableKb` | {'int': 5765} |
| `memTotalKb` | {'int': 5765} |
| `otherPssKb` | {'int': 5765} |
| `processes` | {'int': 5765} |
| `pssFallbackProcesses` | {'int': 5765} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5765} |
| `boundedLogPssKb` | {'int': 5765} |
| `boxNodeOtherPssKb` | {'int': 5765} |
| `cookiePersistPssKb` | {'int': 5765} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5765} |
| `execDaemonWindowProcesses` | {'int': 5765} |
| `execDaemonWindowPssKb` | {'int': 5765} |
| `kind` | {'str': 5765} |
| `playwrightServerPssKb` | {'int': 5765} |
| `playwrightWorkerPssKb` | {'int': 5765} |
| `sandHostPssKb` | {'int': 5765} |
| `sessionSyncPssKb` | {'int': 5765} |
| `supervisorPssKb` | {'int': 5765} |
| `uaGovernorPssKb` | {'int': 5765} |
| `unrecognizedNodeProcesses` | {'int': 5765} |
| `unrecognizedNodePssKb` | {'int': 5765} |
| `webBotAuthPssKb` | {'int': 5765} |
| `windowRouterPssKb` | {'int': 5765} |
| `xfcePanelPssKb` | {'int': 5765} |
| `xvfbPssKb` | {'int': 5765} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1285} |
| `kind` | {'str': 1285} |
| `source` | {'str': 1285} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5765 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
