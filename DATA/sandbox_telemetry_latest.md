# sandbox_telemetry_parse — 2026-12-14 16:24:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1735245 lines=3827
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1695 |
| `process_role_sample` | 1695 |
| `store_fuse_start` | 429 |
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
| `chromeBrowserPssKb` | {'int': 1695} |
| `chromeGpuPssKb` | {'int': 1695} |
| `chromeOtherPssKb` | {'int': 1695} |
| `chromeProcesses` | {'int': 1695} |
| `chromeProfiles` | {'int': 1695} |
| `chromeRendererMaxPssKb` | {'int': 1695} |
| `chromeRendererPssKb` | {'int': 1695} |
| `chromeRenderers` | {'int': 1695} |
| `chromeTabs` | {'int': 1695} |
| `chromeTabsProbedProfiles` | {'int': 1695} |
| `chromeUtilityPssKb` | {'int': 1695} |
| `desktopPssKb` | {'int': 1695} |
| `hostPssKb` | {'int': 1695} |
| `kind` | {'str': 1695} |
| `memAvailableKb` | {'int': 1695} |
| `memTotalKb` | {'int': 1695} |
| `otherPssKb` | {'int': 1695} |
| `processes` | {'int': 1695} |
| `pssFallbackProcesses` | {'int': 1695} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1695} |
| `boundedLogPssKb` | {'int': 1695} |
| `boxNodeOtherPssKb` | {'int': 1695} |
| `cookiePersistPssKb` | {'int': 1695} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1695} |
| `execDaemonWindowProcesses` | {'int': 1695} |
| `execDaemonWindowPssKb` | {'int': 1695} |
| `kind` | {'str': 1695} |
| `playwrightServerPssKb` | {'int': 1695} |
| `playwrightWorkerPssKb` | {'int': 1695} |
| `sandHostPssKb` | {'int': 1695} |
| `sessionSyncPssKb` | {'int': 1695} |
| `supervisorPssKb` | {'int': 1695} |
| `uaGovernorPssKb` | {'int': 1695} |
| `unrecognizedNodeProcesses` | {'int': 1695} |
| `unrecognizedNodePssKb` | {'int': 1695} |
| `webBotAuthPssKb` | {'int': 1695} |
| `windowRouterPssKb` | {'int': 1695} |
| `xfcePanelPssKb` | {'int': 1695} |
| `xvfbPssKb` | {'int': 1695} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 429} |
| `kind` | {'str': 429} |
| `source` | {'str': 429} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1695 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
