# sandbox_telemetry_parse — 2026-12-22 15:50:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7692207 lines=16685
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7505 |
| `process_role_sample` | 7505 |
| `store_fuse_start` | 1663 |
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
| `chromeBrowserPssKb` | {'int': 7505} |
| `chromeGpuPssKb` | {'int': 7505} |
| `chromeOtherPssKb` | {'int': 7505} |
| `chromeProcesses` | {'int': 7505} |
| `chromeProfiles` | {'int': 7505} |
| `chromeRendererMaxPssKb` | {'int': 7505} |
| `chromeRendererPssKb` | {'int': 7505} |
| `chromeRenderers` | {'int': 7505} |
| `chromeTabs` | {'int': 7505} |
| `chromeTabsProbedProfiles` | {'int': 7505} |
| `chromeUtilityPssKb` | {'int': 7505} |
| `desktopPssKb` | {'int': 7505} |
| `hostPssKb` | {'int': 7505} |
| `kind` | {'str': 7505} |
| `memAvailableKb` | {'int': 7505} |
| `memTotalKb` | {'int': 7505} |
| `otherPssKb` | {'int': 7505} |
| `processes` | {'int': 7505} |
| `pssFallbackProcesses` | {'int': 7505} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7505} |
| `boundedLogPssKb` | {'int': 7505} |
| `boxNodeOtherPssKb` | {'int': 7505} |
| `cookiePersistPssKb` | {'int': 7505} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7505} |
| `execDaemonWindowProcesses` | {'int': 7505} |
| `execDaemonWindowPssKb` | {'int': 7505} |
| `kind` | {'str': 7505} |
| `playwrightServerPssKb` | {'int': 7505} |
| `playwrightWorkerPssKb` | {'int': 7505} |
| `sandHostPssKb` | {'int': 7505} |
| `sessionSyncPssKb` | {'int': 7505} |
| `supervisorPssKb` | {'int': 7505} |
| `uaGovernorPssKb` | {'int': 7505} |
| `unrecognizedNodeProcesses` | {'int': 7505} |
| `unrecognizedNodePssKb` | {'int': 7505} |
| `webBotAuthPssKb` | {'int': 7505} |
| `windowRouterPssKb` | {'int': 7505} |
| `xfcePanelPssKb` | {'int': 7505} |
| `xvfbPssKb` | {'int': 7505} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1663} |
| `kind` | {'str': 1663} |
| `source` | {'str': 1663} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7505 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
