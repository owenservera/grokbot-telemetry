# sandbox_telemetry_parse — 2026-12-21 17:26:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6760854 lines=14664
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6596 |
| `process_role_sample` | 6596 |
| `store_fuse_start` | 1460 |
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
| `chromeBrowserPssKb` | {'int': 6596} |
| `chromeGpuPssKb` | {'int': 6596} |
| `chromeOtherPssKb` | {'int': 6596} |
| `chromeProcesses` | {'int': 6596} |
| `chromeProfiles` | {'int': 6596} |
| `chromeRendererMaxPssKb` | {'int': 6596} |
| `chromeRendererPssKb` | {'int': 6596} |
| `chromeRenderers` | {'int': 6596} |
| `chromeTabs` | {'int': 6596} |
| `chromeTabsProbedProfiles` | {'int': 6596} |
| `chromeUtilityPssKb` | {'int': 6596} |
| `desktopPssKb` | {'int': 6596} |
| `hostPssKb` | {'int': 6596} |
| `kind` | {'str': 6596} |
| `memAvailableKb` | {'int': 6596} |
| `memTotalKb` | {'int': 6596} |
| `otherPssKb` | {'int': 6596} |
| `processes` | {'int': 6596} |
| `pssFallbackProcesses` | {'int': 6596} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6596} |
| `boundedLogPssKb` | {'int': 6596} |
| `boxNodeOtherPssKb` | {'int': 6596} |
| `cookiePersistPssKb` | {'int': 6596} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6596} |
| `execDaemonWindowProcesses` | {'int': 6596} |
| `execDaemonWindowPssKb` | {'int': 6596} |
| `kind` | {'str': 6596} |
| `playwrightServerPssKb` | {'int': 6596} |
| `playwrightWorkerPssKb` | {'int': 6596} |
| `sandHostPssKb` | {'int': 6596} |
| `sessionSyncPssKb` | {'int': 6596} |
| `supervisorPssKb` | {'int': 6596} |
| `uaGovernorPssKb` | {'int': 6596} |
| `unrecognizedNodeProcesses` | {'int': 6596} |
| `unrecognizedNodePssKb` | {'int': 6596} |
| `webBotAuthPssKb` | {'int': 6596} |
| `windowRouterPssKb` | {'int': 6596} |
| `xfcePanelPssKb` | {'int': 6596} |
| `xvfbPssKb` | {'int': 6596} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1460} |
| `kind` | {'str': 1460} |
| `source` | {'str': 1460} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6596 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
