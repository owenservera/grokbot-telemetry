# sandbox_telemetry_parse — 2026-12-22 04:06:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7216415 lines=15649
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7042 |
| `process_role_sample` | 7042 |
| `store_fuse_start` | 1553 |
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
| `chromeBrowserPssKb` | {'int': 7042} |
| `chromeGpuPssKb` | {'int': 7042} |
| `chromeOtherPssKb` | {'int': 7042} |
| `chromeProcesses` | {'int': 7042} |
| `chromeProfiles` | {'int': 7042} |
| `chromeRendererMaxPssKb` | {'int': 7042} |
| `chromeRendererPssKb` | {'int': 7042} |
| `chromeRenderers` | {'int': 7042} |
| `chromeTabs` | {'int': 7042} |
| `chromeTabsProbedProfiles` | {'int': 7042} |
| `chromeUtilityPssKb` | {'int': 7042} |
| `desktopPssKb` | {'int': 7042} |
| `hostPssKb` | {'int': 7042} |
| `kind` | {'str': 7042} |
| `memAvailableKb` | {'int': 7042} |
| `memTotalKb` | {'int': 7042} |
| `otherPssKb` | {'int': 7042} |
| `processes` | {'int': 7042} |
| `pssFallbackProcesses` | {'int': 7042} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7042} |
| `boundedLogPssKb` | {'int': 7042} |
| `boxNodeOtherPssKb` | {'int': 7042} |
| `cookiePersistPssKb` | {'int': 7042} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7042} |
| `execDaemonWindowProcesses` | {'int': 7042} |
| `execDaemonWindowPssKb` | {'int': 7042} |
| `kind` | {'str': 7042} |
| `playwrightServerPssKb` | {'int': 7042} |
| `playwrightWorkerPssKb` | {'int': 7042} |
| `sandHostPssKb` | {'int': 7042} |
| `sessionSyncPssKb` | {'int': 7042} |
| `supervisorPssKb` | {'int': 7042} |
| `uaGovernorPssKb` | {'int': 7042} |
| `unrecognizedNodeProcesses` | {'int': 7042} |
| `unrecognizedNodePssKb` | {'int': 7042} |
| `webBotAuthPssKb` | {'int': 7042} |
| `windowRouterPssKb` | {'int': 7042} |
| `xfcePanelPssKb` | {'int': 7042} |
| `xvfbPssKb` | {'int': 7042} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1553} |
| `kind` | {'str': 1553} |
| `source` | {'str': 1553} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7042 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
