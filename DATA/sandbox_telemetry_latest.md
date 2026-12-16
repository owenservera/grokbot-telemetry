# sandbox_telemetry_parse — 2026-12-16 02:17:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3187630 lines=6979
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3108 |
| `process_role_sample` | 3108 |
| `store_fuse_start` | 753 |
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
| `chromeBrowserPssKb` | {'int': 3108} |
| `chromeGpuPssKb` | {'int': 3108} |
| `chromeOtherPssKb` | {'int': 3108} |
| `chromeProcesses` | {'int': 3108} |
| `chromeProfiles` | {'int': 3108} |
| `chromeRendererMaxPssKb` | {'int': 3108} |
| `chromeRendererPssKb` | {'int': 3108} |
| `chromeRenderers` | {'int': 3108} |
| `chromeTabs` | {'int': 3108} |
| `chromeTabsProbedProfiles` | {'int': 3108} |
| `chromeUtilityPssKb` | {'int': 3108} |
| `desktopPssKb` | {'int': 3108} |
| `hostPssKb` | {'int': 3108} |
| `kind` | {'str': 3108} |
| `memAvailableKb` | {'int': 3108} |
| `memTotalKb` | {'int': 3108} |
| `otherPssKb` | {'int': 3108} |
| `processes` | {'int': 3108} |
| `pssFallbackProcesses` | {'int': 3108} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3108} |
| `boundedLogPssKb` | {'int': 3108} |
| `boxNodeOtherPssKb` | {'int': 3108} |
| `cookiePersistPssKb` | {'int': 3108} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3108} |
| `execDaemonWindowProcesses` | {'int': 3108} |
| `execDaemonWindowPssKb` | {'int': 3108} |
| `kind` | {'str': 3108} |
| `playwrightServerPssKb` | {'int': 3108} |
| `playwrightWorkerPssKb` | {'int': 3108} |
| `sandHostPssKb` | {'int': 3108} |
| `sessionSyncPssKb` | {'int': 3108} |
| `supervisorPssKb` | {'int': 3108} |
| `uaGovernorPssKb` | {'int': 3108} |
| `unrecognizedNodeProcesses` | {'int': 3108} |
| `unrecognizedNodePssKb` | {'int': 3108} |
| `webBotAuthPssKb` | {'int': 3108} |
| `windowRouterPssKb` | {'int': 3108} |
| `xfcePanelPssKb` | {'int': 3108} |
| `xvfbPssKb` | {'int': 3108} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 753} |
| `kind` | {'str': 753} |
| `source` | {'str': 753} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3108 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
