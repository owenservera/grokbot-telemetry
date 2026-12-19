# sandbox_telemetry_parse — 2026-12-19 05:12:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6493984 lines=14091
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6335 |
| `process_role_sample` | 6335 |
| `store_fuse_start` | 1411 |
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
| `chromeBrowserPssKb` | {'int': 6335} |
| `chromeGpuPssKb` | {'int': 6335} |
| `chromeOtherPssKb` | {'int': 6335} |
| `chromeProcesses` | {'int': 6335} |
| `chromeProfiles` | {'int': 6335} |
| `chromeRendererMaxPssKb` | {'int': 6335} |
| `chromeRendererPssKb` | {'int': 6335} |
| `chromeRenderers` | {'int': 6335} |
| `chromeTabs` | {'int': 6335} |
| `chromeTabsProbedProfiles` | {'int': 6335} |
| `chromeUtilityPssKb` | {'int': 6335} |
| `desktopPssKb` | {'int': 6335} |
| `hostPssKb` | {'int': 6335} |
| `kind` | {'str': 6335} |
| `memAvailableKb` | {'int': 6335} |
| `memTotalKb` | {'int': 6335} |
| `otherPssKb` | {'int': 6335} |
| `processes` | {'int': 6335} |
| `pssFallbackProcesses` | {'int': 6335} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6335} |
| `boundedLogPssKb` | {'int': 6335} |
| `boxNodeOtherPssKb` | {'int': 6335} |
| `cookiePersistPssKb` | {'int': 6335} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6335} |
| `execDaemonWindowProcesses` | {'int': 6335} |
| `execDaemonWindowPssKb` | {'int': 6335} |
| `kind` | {'str': 6335} |
| `playwrightServerPssKb` | {'int': 6335} |
| `playwrightWorkerPssKb` | {'int': 6335} |
| `sandHostPssKb` | {'int': 6335} |
| `sessionSyncPssKb` | {'int': 6335} |
| `supervisorPssKb` | {'int': 6335} |
| `uaGovernorPssKb` | {'int': 6335} |
| `unrecognizedNodeProcesses` | {'int': 6335} |
| `unrecognizedNodePssKb` | {'int': 6335} |
| `webBotAuthPssKb` | {'int': 6335} |
| `windowRouterPssKb` | {'int': 6335} |
| `xfcePanelPssKb` | {'int': 6335} |
| `xvfbPssKb` | {'int': 6335} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1411} |
| `kind` | {'str': 1411} |
| `source` | {'str': 1411} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6335 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
