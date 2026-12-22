# sandbox_telemetry_parse — 2026-12-22 18:20:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7792081 lines=16903
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7602 |
| `process_role_sample` | 7602 |
| `store_fuse_start` | 1687 |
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
| `chromeBrowserPssKb` | {'int': 7602} |
| `chromeGpuPssKb` | {'int': 7602} |
| `chromeOtherPssKb` | {'int': 7602} |
| `chromeProcesses` | {'int': 7602} |
| `chromeProfiles` | {'int': 7602} |
| `chromeRendererMaxPssKb` | {'int': 7602} |
| `chromeRendererPssKb` | {'int': 7602} |
| `chromeRenderers` | {'int': 7602} |
| `chromeTabs` | {'int': 7602} |
| `chromeTabsProbedProfiles` | {'int': 7602} |
| `chromeUtilityPssKb` | {'int': 7602} |
| `desktopPssKb` | {'int': 7602} |
| `hostPssKb` | {'int': 7602} |
| `kind` | {'str': 7602} |
| `memAvailableKb` | {'int': 7602} |
| `memTotalKb` | {'int': 7602} |
| `otherPssKb` | {'int': 7602} |
| `processes` | {'int': 7602} |
| `pssFallbackProcesses` | {'int': 7602} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7602} |
| `boundedLogPssKb` | {'int': 7602} |
| `boxNodeOtherPssKb` | {'int': 7602} |
| `cookiePersistPssKb` | {'int': 7602} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7602} |
| `execDaemonWindowProcesses` | {'int': 7602} |
| `execDaemonWindowPssKb` | {'int': 7602} |
| `kind` | {'str': 7602} |
| `playwrightServerPssKb` | {'int': 7602} |
| `playwrightWorkerPssKb` | {'int': 7602} |
| `sandHostPssKb` | {'int': 7602} |
| `sessionSyncPssKb` | {'int': 7602} |
| `supervisorPssKb` | {'int': 7602} |
| `uaGovernorPssKb` | {'int': 7602} |
| `unrecognizedNodeProcesses` | {'int': 7602} |
| `unrecognizedNodePssKb` | {'int': 7602} |
| `webBotAuthPssKb` | {'int': 7602} |
| `windowRouterPssKb` | {'int': 7602} |
| `xfcePanelPssKb` | {'int': 7602} |
| `xvfbPssKb` | {'int': 7602} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1687} |
| `kind` | {'str': 1687} |
| `source` | {'str': 1687} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7602 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
