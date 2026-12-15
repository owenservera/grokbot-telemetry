# sandbox_telemetry_parse — 2026-12-15 13:57:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2650007 lines=5815
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2585 |
| `process_role_sample` | 2585 |
| `store_fuse_start` | 637 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2585} |
| `chromeGpuPssKb` | {'int': 2585} |
| `chromeOtherPssKb` | {'int': 2585} |
| `chromeProcesses` | {'int': 2585} |
| `chromeProfiles` | {'int': 2585} |
| `chromeRendererMaxPssKb` | {'int': 2585} |
| `chromeRendererPssKb` | {'int': 2585} |
| `chromeRenderers` | {'int': 2585} |
| `chromeTabs` | {'int': 2585} |
| `chromeTabsProbedProfiles` | {'int': 2585} |
| `chromeUtilityPssKb` | {'int': 2585} |
| `desktopPssKb` | {'int': 2585} |
| `hostPssKb` | {'int': 2585} |
| `kind` | {'str': 2585} |
| `memAvailableKb` | {'int': 2585} |
| `memTotalKb` | {'int': 2585} |
| `otherPssKb` | {'int': 2585} |
| `processes` | {'int': 2585} |
| `pssFallbackProcesses` | {'int': 2585} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2585} |
| `boundedLogPssKb` | {'int': 2585} |
| `boxNodeOtherPssKb` | {'int': 2585} |
| `cookiePersistPssKb` | {'int': 2585} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2585} |
| `execDaemonWindowProcesses` | {'int': 2585} |
| `execDaemonWindowPssKb` | {'int': 2585} |
| `kind` | {'str': 2585} |
| `playwrightServerPssKb` | {'int': 2585} |
| `playwrightWorkerPssKb` | {'int': 2585} |
| `sandHostPssKb` | {'int': 2585} |
| `sessionSyncPssKb` | {'int': 2585} |
| `supervisorPssKb` | {'int': 2585} |
| `uaGovernorPssKb` | {'int': 2585} |
| `unrecognizedNodeProcesses` | {'int': 2585} |
| `unrecognizedNodePssKb` | {'int': 2585} |
| `webBotAuthPssKb` | {'int': 2585} |
| `windowRouterPssKb` | {'int': 2585} |
| `xfcePanelPssKb` | {'int': 2585} |
| `xvfbPssKb` | {'int': 2585} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 637} |
| `kind` | {'str': 637} |
| `source` | {'str': 637} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2585 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
