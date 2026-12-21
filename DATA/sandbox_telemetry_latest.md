# sandbox_telemetry_parse — 2026-12-21 18:18:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6793452 lines=14733
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6628 |
| `process_role_sample` | 6628 |
| `store_fuse_start` | 1465 |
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
| `chromeBrowserPssKb` | {'int': 6628} |
| `chromeGpuPssKb` | {'int': 6628} |
| `chromeOtherPssKb` | {'int': 6628} |
| `chromeProcesses` | {'int': 6628} |
| `chromeProfiles` | {'int': 6628} |
| `chromeRendererMaxPssKb` | {'int': 6628} |
| `chromeRendererPssKb` | {'int': 6628} |
| `chromeRenderers` | {'int': 6628} |
| `chromeTabs` | {'int': 6628} |
| `chromeTabsProbedProfiles` | {'int': 6628} |
| `chromeUtilityPssKb` | {'int': 6628} |
| `desktopPssKb` | {'int': 6628} |
| `hostPssKb` | {'int': 6628} |
| `kind` | {'str': 6628} |
| `memAvailableKb` | {'int': 6628} |
| `memTotalKb` | {'int': 6628} |
| `otherPssKb` | {'int': 6628} |
| `processes` | {'int': 6628} |
| `pssFallbackProcesses` | {'int': 6628} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6628} |
| `boundedLogPssKb` | {'int': 6628} |
| `boxNodeOtherPssKb` | {'int': 6628} |
| `cookiePersistPssKb` | {'int': 6628} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6628} |
| `execDaemonWindowProcesses` | {'int': 6628} |
| `execDaemonWindowPssKb` | {'int': 6628} |
| `kind` | {'str': 6628} |
| `playwrightServerPssKb` | {'int': 6628} |
| `playwrightWorkerPssKb` | {'int': 6628} |
| `sandHostPssKb` | {'int': 6628} |
| `sessionSyncPssKb` | {'int': 6628} |
| `supervisorPssKb` | {'int': 6628} |
| `uaGovernorPssKb` | {'int': 6628} |
| `unrecognizedNodeProcesses` | {'int': 6628} |
| `unrecognizedNodePssKb` | {'int': 6628} |
| `webBotAuthPssKb` | {'int': 6628} |
| `windowRouterPssKb` | {'int': 6628} |
| `xfcePanelPssKb` | {'int': 6628} |
| `xvfbPssKb` | {'int': 6628} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1465} |
| `kind` | {'str': 1465} |
| `source` | {'str': 1465} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6628 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
