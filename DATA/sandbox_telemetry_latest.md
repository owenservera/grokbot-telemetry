# sandbox_telemetry_parse — 2026-12-16 12:23:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3616998 lines=7903
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3526 |
| `process_role_sample` | 3526 |
| `store_fuse_start` | 841 |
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
| `chromeBrowserPssKb` | {'int': 3526} |
| `chromeGpuPssKb` | {'int': 3526} |
| `chromeOtherPssKb` | {'int': 3526} |
| `chromeProcesses` | {'int': 3526} |
| `chromeProfiles` | {'int': 3526} |
| `chromeRendererMaxPssKb` | {'int': 3526} |
| `chromeRendererPssKb` | {'int': 3526} |
| `chromeRenderers` | {'int': 3526} |
| `chromeTabs` | {'int': 3526} |
| `chromeTabsProbedProfiles` | {'int': 3526} |
| `chromeUtilityPssKb` | {'int': 3526} |
| `desktopPssKb` | {'int': 3526} |
| `hostPssKb` | {'int': 3526} |
| `kind` | {'str': 3526} |
| `memAvailableKb` | {'int': 3526} |
| `memTotalKb` | {'int': 3526} |
| `otherPssKb` | {'int': 3526} |
| `processes` | {'int': 3526} |
| `pssFallbackProcesses` | {'int': 3526} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3526} |
| `boundedLogPssKb` | {'int': 3526} |
| `boxNodeOtherPssKb` | {'int': 3526} |
| `cookiePersistPssKb` | {'int': 3526} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3526} |
| `execDaemonWindowProcesses` | {'int': 3526} |
| `execDaemonWindowPssKb` | {'int': 3526} |
| `kind` | {'str': 3526} |
| `playwrightServerPssKb` | {'int': 3526} |
| `playwrightWorkerPssKb` | {'int': 3526} |
| `sandHostPssKb` | {'int': 3526} |
| `sessionSyncPssKb` | {'int': 3526} |
| `supervisorPssKb` | {'int': 3526} |
| `uaGovernorPssKb` | {'int': 3526} |
| `unrecognizedNodeProcesses` | {'int': 3526} |
| `unrecognizedNodePssKb` | {'int': 3526} |
| `webBotAuthPssKb` | {'int': 3526} |
| `windowRouterPssKb` | {'int': 3526} |
| `xfcePanelPssKb` | {'int': 3526} |
| `xvfbPssKb` | {'int': 3526} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 841} |
| `kind` | {'str': 841} |
| `source` | {'str': 841} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3526 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
